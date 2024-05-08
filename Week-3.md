# Bouwen ⚒

Javascript opnieuw ingedeeld na de feedback van justus op de code

```js

// 1. Opzetten van de webserver

// Importeer de zelfgemaakte functie fetchJson uit de ./helpers map
import fetchJson from './helpers/fetch-json.js'

// Importeer het npm pakket express uit de node_modules map
import express from 'express'

// Stel het basis endpoint in
const apiUrl = 'https://fdnd-agency.directus.app/items'
const storyData = await fetchJson(apiUrl + '/tm_story')

let likes = {}

// Maak een nieuwe express app aan
const app = express()

// Stel ejs in als template engine
// View engine zorgt ervoor dat data die je ophaalt uit de api , waar je in je code dingen mee doet, daar html van maakt
app.set('view engine', 'ejs')

// Stel de map met ejs templates in
app.set('views', './views')

// Gebruik de map 'public' voor statische resources, zoals stylesheets, afbeeldingen en client-side JavaScript
app.use(express.static('public'))

// Zorg dat werken met request data makkelijker wordt
app.use(express.urlencoded({ extended: true }));



/*** Routes & data ***/
// Maak een GET route voor de index
// Stap 1
app.get('/', function(request, response) {
  response.render('index')
})

// Stap 2
app.get('/lessons', function(request, response) {
  Promise.all([
  fetchJson('https://fdnd-agency.directus.app/items/tm_story'),
  fetchJson('https://fdnd-agency.directus.app/items/tm_language'),
  fetchJson('https://fdnd-agency.directus.app/items/tm_playlist'),
  fetchJson('https://fdnd-agency.directus.app/items/tm_audio')]).then(([storyData, languageData, playlistData, audioData]) => {
    response.render('lessons', {stories: storyData.data, 
      language: languageData.data,
      playlist: playlistData.data,
      audio: audioData.data,
      likes: likes
    })
  });
})

app.get('/all-stories', function(request, response) {
  Promise.all([
  fetchJson('https://fdnd-agency.directus.app/items/tm_story'),
  fetchJson('https://fdnd-agency.directus.app/items/tm_language')]).then(([storyData, languageData]) => {
    response.render('all-stories', {
      stories: storyData.data,
      language: languageData.data
    })
  });
})

// Maak een POST route voor het verwerken van like/unlike acties
app.post('/:playlistId/like-or-unlike', function(request, response) {
    
    // Implement the logic to handle liking or unliking the playlist
    if (request.body.actionn === 'liked') {
      // Handle 'like' action
      likes[Number(request.params.playlistId)] = true
    } else if (request.body.actionn === 'unliked') {
      likes[Number(request.params.playlistId)] = false
    } 

    if (request.body.enhanced) {
      // Haal de playlists uit de API op..
      // Geef die playlists _en_ de likes door aan de liked-playlist.ejs partial, en render die
      fetchJson('https://fdnd-agency.directus.app/items/tm_playlist').then((playlistData) => {
        response.render('partials/liked-playlist', {
          playlist: playlistData.data,
          likes: likes
        })
      });
      likes[Number(request.params.playlistId)] = true
    } else {
      response.redirect(303, '/lessons')
    }
  })


// 3. Start de webserver
// Stel het poortnummer in waar express op moet gaan luisteren
app.set('port', process.env.PORT || 8000)

// Start express op, haal daarbij het zojuist ingestelde poortnummer op
app.listen(app.get('port'), function () {
  // Toon een bericht in de console en geef het poortnummer door
  console.log(`Application started on http://localhost:${app.get('port')}`)
})

```

# Integreren ✈️

Live zetten
Ik ga mijn website live gezet met behulp van render:

Op de Render website:
* Klik op new +;
* Kies Web Service;
* Build en deploy from vanuit je Git repository;
* Connect je repository;
* Volg de aangegeven stappen;
* Deploy je website en ga live;

# Testen ✅

![image](https://github.com/Patrickkhr/user-experience-enhanced-website/assets/143999685/17ea244a-d14a-47be-8159-c0a03d5510f8)
