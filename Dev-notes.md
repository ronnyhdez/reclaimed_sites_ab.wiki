# Webpage

There is a specific branch for this: gh-pages
There is no `docs/` directory output for rendered sites. 
Everything is rendered to gh-pages branch.
Must be done with command `quarto publish gh-pages --no-browser` (Always with no browser flag)

# GEE authentication

Documentation is [here](https://developers.google.com/earth-engine/guides/auth)
Once the token is obtained and approved, quarto renders output without any problem.
The leaftoolbox modules must be imported **after** importing ee module and the authentication steps

# Libraries

The environment is setup with `pipenv`
Run always `pipenv shell` before working on repo.

# Convert qmd to jupyter

```
quarto convert basics-jupyter.ipynb # converts to qmd
quarto convert basics-jupyter.qmd   # converts to ipynb
```