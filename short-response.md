# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**

A server is a computer or hardware that sends responses to a client with data, whenever the client sends a request to the server. The HTTP request-response cycle works like this, the client makes a HTTP request to a server with a specific endpoint, and method depending on what they want to do **(create, read, update, delete)**. The methods the client could send depends on what they want to do **(CRUD)** are **GET, POST, PATCH, DELETE**. **GET** method recieves data, **POST** creates, **PATCH** updates, and **DELETE** deletes. The method would go with a specific enpoint that will also do what ever the client wants to do **(CRUD)**. The header is the metadata in the request, so it has information about the Content-Type, to tell the server what format the request body is in. It has the Authorization, depending if he API had any API keys or tokens, and it has information telling the server what format the client can handle. For the body of the request, that contains data that the client wants to send to the server, this is typically used with POST because we want the server to create something with the data we are sending and PATCH because we want the server to update something with the data we are sending in the body. The response is what the server sends back after it recieves the request from the client. In the response we would send a status code depending if the response was successful or not, and this lets the client know. Status codes could be 200s for successful request and repsonse, 400s for a client side error, or a error that the request had that the client made, and 500s when its a server side error, the server failed to fulfull a valid request. More specific ones are 201 for succesful creation of a resource, 204 when request was successful but no content to return and 404 when the request resource doesn't exisit. The headers in the response would be the Content-Type, tells the client what format the response body is in. The body of the response would contain the data that we are trying to send back to the client, for example maybe a data about posts that the client wanted.

An analogy for this would be a person sending a package to a company to . First we would have to specify the address of the package, which would be the endpoint. What we want from that company or if we want anything at all from the company which would be the method. What the type of item sending and what we want back from the to the company which would be the header, and what we are sending inside of the package would be the request body. Then when the company recieves a package, depending if they have the item that we want they would send us what item we will recieve which is the header, what type of item that is in the package, that would be the response body, and the status if they were able to find the item or send the item back.



## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**
Middleware are functions that will be exectuted during the response-request cycle. Everytime there is a incoming HTTP request. This differs from a regular controller because controllers are only executed on specfic endpoints and methods like **GET** or **POST**. The role of the `next()` is to go to the next middleware funtion. An example of a middleware function that is important is if we want to see and log everytime a new request is made to the server than you can do something like this. 

```js
const logRoutes = (req, res, next) => {
  const time = (new Date()).toLocaleString();
  console.log(`${req.method}: ${req.originalUrl} - ${time}`);
  next();
};

app.use(logRoutes);
```

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**
Its dangerous to use API keys in client-side (frontend) code because when a user enters into a webpage all the frontend code will be displayed on their browser and they could just inspect the page to find the API key and use it for their own benifit. The backend server solves this problem because we can use the backend to hold the the API key and fetch the data for the client and then send the data to the client. This way the API key wont be stored inside of the front end and users wont be able to inspect and view the API key. When we fetch the data in the backend with the API key held in the backend we turn the server as a proxy server or a middle man connecting the client server to the server that holds the data. To hold API key in secure place we use enviornment variables which store important information that we dont want to be shown. We do this by creating an `.env` file and placing the API key inside of it. We then use the `dotenv` package which provides a `dotenv.config()` method which looks for all the `.env` files and puts them in a `process.env` object. This allows us to use a enviorment variable to access the API key. We went add the `.env` file to the `.gitignore` file so that whenever we push to GitHub it doesn't send the `.env` file, because if we acidently would've pushed it to github then over developers would be able to see our API and use it for their own.  

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**
One thing that could be true is the endpoint url is not correct, for example `/api/bookmarks/1` is the endpoint they are using but it could `/api/bookmark` this doesn't direct the client to the right endpoint giving an error. Another thing is the endpoint might not be using the id parameter. For example the endpoint in the backend could be `/api/bookmarks` and the client is using `/api/bookmarks/1` which they are expecting the backend endpoint to hold a parameter but the backend enpoint isn't holding anything. One other thing is the method in the backend might but be `PATCH` but `PUT` which gives an error.  
