We use the awesome [hugo-cite](https://github.com/loup-brun/hugo-cite) plugin to enable in-text citations and bibliography management. Read the [docs](https://labs.loupbrun.ca/hugo-cite/) for instructions on how to use it. 

There is one single bibliography file located at `./static/bibliography.json` for the whole website. To use it within a post, set the YAML attribute to point to the path. This should already work out of the box if you are using archetypes to create new posts. 
```
bibFile: static/bibliography.json
```

To add new literature to the bibliography file, save it to your citation management software and export the item as CSL-JSON. Then, append the JSON to the `bibliography.json`. 

The custom CSS file for hugo-cite is located at `themes/papermod/assets/css/extended/hugo-cite.css`. 