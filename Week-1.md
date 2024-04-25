# Analyseren 🕵🏻

## Inventarisatie Tumi Mundo

Ik heb gekeken naar wat er moet gebeuren en heb de bestaande informatie samengevoegd in een project board en issues ingeschoten voor mezelf hierdoor heb ik een goed beeld heb over wat ik moet gaan doen en hierdoor kan ik en mijn team makkelijk informatie terug vinden en toevoegen.

Wat komt mij bekend voor, wat heb ik al vaker gedaan en wat lijkt me lastig

Ik heb al eerder een interactie gemaakt, de interactie werkt nu nog met een page refresh. Ik weet nu nog niet heel goed wat ik moet gaan doen om de interactie beter te maken en om ervoor te zorgen dat de interactie werkt zonder page refresh.
 
[Project Board](https://github.com/users/Patrickkhr/projects/3/views/1)

https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch


### Analyse feedback opdrachtgever

#### Algemene Feedback

* Images toevoegen voor playlists die je wilt toevoegen.

* Met Procenten op de hoofdpagina werken, dat komt minder hard over.

* De make a playlist button vooraan zetten.

#### Mijn Feedback
* Pagina/slide nummers toevoegen.

* Niet elke story taal weergeven alleen de geselecteerde talen.

#### Positief

* Goed werkende interacties gebouwd.

* Het ziet er clean & goed uit.

* Goed het ontwerp omgezet naar code.

### Todo list

* Uitzoeken hoe ik een interactie kan maken die je met client-side scripting kan verrijken

* De client-side interactie verrijken met loading states, feedback en success states

* 


# Ontwerpen 🎨

Een UML diagram is een manier om systemen en software te visualiseren met behulp van Unified Modeling Language (UML). Ik heb voor dit project meerdere UML-diagrammen gemaakt om een beter inzicht te krijgen over hoe het ik project kon gaan maken

<img width="787" alt="image" src="https://github.com/Patrickkhr/user-experience-enhanced-website/assets/143999685/6f608624-6d2b-4e5d-bc99-18f2fac35c14">

![image](https://github.com/Patrickkhr/user-experience-enhanced-website/assets/143999685/ea58a624-ad9e-471f-98d3-82193072f915)


![image](https://github.com/Patrickkhr/user-experience-enhanced-website/assets/143999685/a3e1e6ed-e35f-4e1f-8b93-a8b815ce2b37)


# Bouwen ⚒

Ik ben bezig geweest met het refactoren van mijn code, dit heb ik gedaan door de stories, liked-playlists en suggested-playlists in partials te zetten. Hierdoor is mijn ook code overzichtelijker en kan ik de playlists makkelijker op meerdere plekken gebruiken.


``` ejs

<section>
    <div>
      <h2>All stories</h2>
      <a href="/all-stories"><h3>Show all</h3></a>
    </div>
    <form action="/" method="get">
    <% language.forEach(language => { %>
      <button aria-label="language" type="button">
        <img src="https://fdnd-agency.directus.app/assets/<%= language.flag %>" width="22" height="16"
          onerror="this.onerror=null;this.src='Placeholder-1.png';" alt="language flag">
        <%- language.language %>
      </button>
      <% }) %>
    </form>

    <%- include('./partials/stories') %>

    <span class="tab-buttons">
      <button id="prevBtn" aria-label="previous"><</button>
      <button id="nextBtn" aria-label="next">></button>
    </span>
  </section>

```

``` ejs

<section>
    <h2>Liked playlists</h2>
    <div class="liked-playlist">
      <% if (playlist.filter(playlistItem => likes[playlistItem.id]).length > 0) { %>
        <%- include('./partials/liked-playlist') %>
      <% } else { %>
        <div>
          <p>You have no liked playlists.</p>
        </div>
      <% } %>
    </div>


    <h2>Suggested playlists</h2>
    <div>
      <% if (playlist.filter(playlistItem => !likes[playlistItem.id]).length > 0) { %>
      <ul>
        <%- include('./partials/suggested-playlist') %>
      </ul>
      <% } else { %>
        <div>
          <p>no suggested playlists</p>
        </div>
      <% } %>
    </div>
  </section>

```

Ook ben ik bezig geweest met het optimaliseren van CLS, ik heb overal in mijn code bij de img tags de juiste width en height meegegeven zodat bij het laden de pagina niet verplaats maar er al ruimte gemaakt wordt voor de image.

``` ejs

<img src="https://fdnd-agency.directus.app/assets/<%= language.flag %>" width="22" height="16"
          onerror="this.onerror=null;this.src='Placeholder-1.png';" alt="language flag">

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

![image](https://github.com/Patrickkhr/user-experience-enhanced-website/assets/143999685/7a428dea-eddc-45dd-b6b9-c01fa70e68dd)

![image](https://github.com/Patrickkhr/user-experience-enhanced-website/assets/143999685/58df63cc-c77a-4150-ac16-3c4747aef32b)
