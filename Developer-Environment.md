## Dependencies
1. Install Node.js and NPM

## Editor
We recommend using VSCode. But regardless of your editor, you should use Prettier (formatter) to ensure consistent code convention. The reasons for choosing these tools is because they are commonly used and easy to set up.

## Email Testing
We are using mailpit to test emails during development. To get started, install and start mailpit. If you are MacOS, this is done easily via

```
brew install mailpit
brew services start mailpit
```

The SMTP server is served on port 1025. You can view sent and recieved emails on  port 8025.

# Environment Variables

## Backend
We are using Node.js with Express on the backend. We use the dotenv package to manage environment variables, which can be accessed in code with process.env.<variable name>.

> TODO: we use nodemon for development, but this is unsuitable for production.

Put the following in `<project root>/server/config.env`

```
MONGO_URI=mongodb+srv://admin:admin123@cluster0.cu1f1q0.mongodb.net/
EMAIL_ADDRESS=beautyconsultinggt@gmail.com
EMAIL_PASSWORD=Jdd4103!
HOST=localhost
```

Make sure that npm start for the backend is mapped to nodemon --env-file=config.env server.js

## Frontend
On the frontend, we are using Expo, which handle environment variables [slightly differently](https://docs.expo.dev/guides/environment-variables/). The main difference is that all variables must start with `EXPO_PUBLIC_`. This is because Expo statically replaces instances of `process.env.EXPO_PUBLIC_<variable>` instead of creating an actual process.env object like dotenv would. 

Another difference with Expo Go is that since the apps are often running on a different device (phone) than the device hosting the backend (computer), the app should not make requests to localhost. To get around this, we need to set EXPO_PUBLIC_API_URL to the IP address of the backend. 

To get the IP address (on Mac), use
```
ifconfig | grep "inet " | grep -Fv 127.0.0.1 | awk '{print $2}'
```

> We cannot put this command directly in the .env files because Expo does not seem to evaluate bash commands in .env files. Not confirmed though, maybe I didn't try hard enough to get it to work.

## Development vs. Production

Environment variables will be different for local development and production deployment of the application.  

> TODO: clarify production environment, `.env.development`, and `.env.production`

More details found here https://github.com/bkeepers/dotenv/blob/c6e583a/README.md#what-other-env-files-can-i-use