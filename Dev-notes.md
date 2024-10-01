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

# Add data files with git LFS

Data files are in the `data/` folder. All of them are `.pkl` files.

1. * If git LFS not installed: `git lfs install`
1. * To track files: `git lfs track "*.psd"`
1. * Stage changes: `git add .gitattributes` and `git add data/`
1. * Commit changes: `git commit -m ...` 
1. * Push changes: `git push`

The push is going to take a bit of time, given the size of the files.