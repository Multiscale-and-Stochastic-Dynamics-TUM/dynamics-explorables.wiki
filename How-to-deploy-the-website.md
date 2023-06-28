The website is currently deployed to GitHub Pages using GitHub Actions. In practical terms, this means that the website updates automatically whenever the `main` branch changes. This way, if you simply want to add content to the website, all you need to do is to merge a PR into main. You can see the status of the GitHub action in the "Actions" tab. Once the script successfully finishes running, the website will be updated.

Here is a [guideline](https://gohugo.io/hosting-and-deployment/hosting-on-github/) from Hugo on deploying websites on GitHub.

### How to change the domain name
To change the domain name from the default one, go to Settings → Pages → Custom domain and enter the new domain name.

<img src="https://github.com/Multiscale-and-Stochastic-Dynamics-TUM/dynamics-explorables/assets/49677250/9f5e0c0b-31e1-4472-9220-86691c3e0e68" width=600 />

After a few minutes, the website will be automatically deployed on the new domain. 

### (Advanced) How to tweak the deployment process
To change anything in the way the website is deployed, change the YAML file at `.github/workflows/hugo.yml`. Refer to the Hugo documentation for any details. 