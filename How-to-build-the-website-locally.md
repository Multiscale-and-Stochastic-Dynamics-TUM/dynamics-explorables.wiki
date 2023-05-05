To run the project locally, first clone the repo and change into `dynamics-explorables/dynamics-explorables` folder:

```bash
git clone https://github.com/Multiscale-and-Stochastic-Dynamics-TUM/dynamics-explorables
cd dynamics-explorables/dynamics-explorables
```

The website is built using [Hugo](https://gohugo.io/), a fast static-site generator. You will need to install it if you want to build the project locally. For Debian systems, do 

```bash
sudo apt install hugo
```

For any other systems, refer to the official Hugo [installation guidelines](https://gohugo.io/installation/). 

Then, install all npm dependencies

```bash
npm install
```

and run a local server:

```bash
npm run hugo-server
```

The website will open in http://localhost:1313/. 