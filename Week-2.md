# Bouwen ⚒

Ik heb een enhanced versie gemaakt voor mijn like button om de user experience te verbeteren. Ik heb een client side fetch gemaakt waardoor de pagina niet meer gerefreshed wordt als je op de like button klikt.

``` js
let forms = document.querySelectorAll('form.like-playlist');

forms.forEach(function(form) {
    form.addEventListener('submit', function(event) {
        
        
        let data = new FormData(this);
        data.append("enhanced", true);
        
        
        fetch(this.action, {
            method: this.method,
            body: new URLSearchParams(data),
        })
        .then(function (response) {
            return response.text()
        }).then(function(responseHTML) {
            document.querySelector(".liked-playlist").innerHTML = responseHTML
            console.log(responseHTML);
        })
        
        event.preventDefault();
    });
});

```

De server code voor als de enhanced versie gebruikt wordt

```js

   if (request.body.enhanced) {
      // Haal de playlists uit de API op..
      // Geef die playlists _en_ de likes door aan de liked-playlist.ejs partial, en render die
      fetchJson('https://fdnd-agency.directus.app/items/tm_playlist').then((playlistData) => {
        response.render('partials/liked-playlist', {
          playlist: playlistData.data,
          likes: likes
        })
      });
      likes[playlistId] = true
    } else {
      likes[playlistId] = false
      response.redirect(303, '/lessons')
    }

```


Ik heb de user experience verbeterd door nieuwe afbeelding formaten te gebruiken zoals avif en webp

``` ejs

            <picture>
              <% if (playlist.image ==null) { %>
                <img class="playlist-img" src='Placeholder-1.png' width="112" height="95">
              <% } else { %>
                <source srcset="https://fdnd-agency.directus.app/assets/<%= playlist.image %>?format=avif" type="image/avif">
                <source srcset="https://fdnd-agency.directus.app/assets/<%= playlist.image %>?format=webp" type="image/webp">
                <img class="playlist-img" src="https://fdnd-agency.directus.app/assets/<%= playlist.image %>?format=webp" width="112" 
                height="95" 
                loading="lazy" onerror="this.onerror=null;this.src='Placeholder-1.png';" alt="playlist">
              <% } %>
            </picture>
```

Ook heb ik overal in mijn code loading: lazy toegevoegd om de performance te verbeteren

``` ejs

<img class="playlist-img" src="https://fdnd-agency.directus.app/assets/<%= playlist.image %>?format=webp" width="112" height="95" 
                loading="lazy" onerror="this.onerror=null;this.src='Placeholder-1.png';" alt="playlist">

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

### Performence audit voor het verbeteren van de user experience met behulp van nieuwe afbeeldingsformaten

![image](https://github.com/Patrickkhr/user-experience-enhanced-website/assets/143999685/7a428dea-eddc-45dd-b6b9-c01fa70e68dd)

![image](https://github.com/Patrickkhr/user-experience-enhanced-website/assets/143999685/10eacdbb-ba75-4be8-bc55-39cce28f6a68)


### Performence audit na het verbeteren van de user experience met behulp van nieuwe afbeeldingsformaten

De perfomance score is omhoog gegaan en de diagnostics over server images in next-gen formats en LCP zijn hierdoor opgelost

![image](https://github.com/Patrickkhr/user-experience-enhanced-website/assets/143999685/ca408be4-90bc-436a-8e7b-e53666f59a03)

![image](https://github.com/Patrickkhr/user-experience-enhanced-website/assets/143999685/4dac7bd7-83b8-4d26-8990-a73beef6902f)
