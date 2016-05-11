**Clone, and install**

```
	// Development repo
	cd /your/dev/folder

	// Clone the project
	git clone https://github.com/sp90/prototype-builder.git
	
	// Go into the project
	cd prototype-builder
	
	// Install project files
	npm install

	// Get third party libs
	bower install
```

**Build, and watch**

```
	// Start node server on port 3000
	npm start
	
	// Build files
	gulp

	// Watch for changes
	gulp watch
```

### Test your code

```
	karma start karma-conf.js
```

### Run in docker

You can run it anywhere that has docker installed and running, so it's easy to deploy

```
	// You need docker to run this see [DOCKER](https://docs.docker.com/engine/installation/)
	npm run docker-start

	// If you already have it running and wanna kill it
        docker kill prototype

	// If you already have it running and wanna remove it
        docker rm prototype
```