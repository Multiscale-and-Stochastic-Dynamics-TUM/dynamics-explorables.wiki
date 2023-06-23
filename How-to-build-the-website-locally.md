To run the project locally, first clone the repo and change into the project folder:

```bash
git clone https://github.com/Multiscale-and-Stochastic-Dynamics-TUM/dynamics-explorables
cd dynamics-explorables
```

The website is built using [Hugo](https://gohugo.io/), a fast static-site generator. You will need to install it if you want to build the project locally. For Debian systems, do 

```bash
sudo apt install hugo
```

For any other systems, refer to the official Hugo [installation guidelines](https://gohugo.io/installation/). 

Furthermore, install npm if it is not installed already:
```bash
sudo apt install npm
```

Then, install all npm dependencies

```bash
npm install
```

and run a local server:

```bash
npm run hugo-server
```

The website will open in http://localhost:1313/. 