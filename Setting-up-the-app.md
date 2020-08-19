# Downloading code

#### Windows
We need to open the program "Git Bash". (Click the start menu icon, then type "git bash", and press enter). A black window should pop up `your name@computer-name MINGW63 ~`

Click on the window, then type `git clone https://github.com/austinkregel/finance`, and press enter. That will download the code to a folder called `finance`, you can find the finance folder here `C:\Users\YOUR USER NAME\finance`.

#### Mac
Open a terminal, then type `git clone https://github.com/austinkregel/finance`, and press enter. That will download the code to a folder called `finance`.

# Configuring the project (Environment variables)
In your `finance` folder, you'll find a file called `.env.example` copy that file and name it `.env`

Then run this command 
```
docker exec -it finance-php php artisan key:gen
```
It will update the `.env` file's `APP_KEY` value.

Your `APP_NAME` will reflect what will be displayed in the top left of the website.

Your `DB_*` variables are related to the database that will be used to power account storage. (These are passed directly to Laravel, so [please refer to to their documentation for what's "vald"](https://laravel.com/docs/7.x/database#introduction).

Your `REDIS_*` variables are related to the Redis service which is used for background job processing. (These are passed directly to Laravel, so [please refer to to their documentation for what's "vald"](https://laravel.com/docs/7.x/redis#configuration).

Your `MAIL_*` variables are related to how this app sends emails to you. By default we just log your mail to you logs.(These are passed directly to Laravel, so [please refer to to their documentation for what's "vald"](https://laravel.com/docs/7.x/mail#introduction).

The `PLAID_*` variables are what we need from the [Plaid Dashboard](https://dashboard.plaid.com/overview/development). Copy the client id to `PLAID_CLIENT_ID`, your public key to `PLAID_PUBLIC_KEY`, and your "Development" secret to `PLAID_SECRET`.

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

# Registering
You should now be able to click "Register" in the top right. Fill out the form, you will use these credentials every time you access the website.

# Linking your bank account.
Once you're registered, click "Settings" on the top right. Once the next page loads click "Link new account" in the top right. It will open a new window where you can search for your financial institution. You can link mortgages, bank accounts, student loan accounts, and more.
