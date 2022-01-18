# Google Search Guide
- Authors Billy, Sarah
- Image location: <img src="https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/static/images/APCompSciA.webp" height="40">

## Purpose:
- This wiki page will contain step-by-step directions that will enable the reader to create a search function that uses the google search engine to look up their deployed project online.  

***

# Step 1 HTML: Creating The Search Bar
```
<form id="form"> 
  <input type="search" id="query" name="q" placeholder="Search...">
  <button>Search</button>
</form>
```

```
const f = document.getElementById('form');
const q = document.getElementById('query');
const google = 'https://www.google.com/search?q=site%3A+';
const site = 'pagedart.com';

function submitted(event) {
  event.preventDefault();
  const url = google + site + '+' + q.value;
  const win = window.open(url, '_blank');
  win.focus();
}

f.addEventListener('submit', submitted);
```

