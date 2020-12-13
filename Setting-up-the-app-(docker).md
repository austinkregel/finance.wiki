(This assumes you already have docker and docker-compose installed...)

# Building our Docker containers
Type `docker-compose build` while in the finance directory, press enter, and wait for the command to finish. (It will take some time... 10+ minutes)

# Compiling our assets
Every installation needs to compile the JavaScript assets on their own due to needing your own Plaid keys.

In your "git bash" window, and in your "finance" directory run the following commands.

```
 docker run -it -v "`pwd`:/app" -w /app node yarn
 docker run -it -v "`pwd`:/app" -w /app node yarn run dev
```

# Starting the finance app
Once it completes run `docker-compose up -d`, press enter, then go to [http://localhost](http://localhost). The website should load and display a login page.
