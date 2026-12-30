
# API

## What is an API?

API stands for **Application Programming Interface**.

An API is a way for two different software applications to communicate with each other. In short, it is a contract that lets one program ask another for data or actions.

**For example:**

- Your weather app needs today's weather information.
- It sends a request to a weather service through an API.
- The weather service checks its database.
- It sends the weather information back.
- Your app displays: "Today's temperature is 25°C."

The API acts as the communication channel between these two applications.

![What is an API](images/what-is-an-api.png)

---

### Let's understand with a real-life example

Imagine you open the Zomato app.

You search for restaurants near you.

What happens behind the scenes?

![Zomato API Example](images/zomato-api-example.png)

Notice something important?

Your Zomato app doesn't need to know how Zomato's entire database works. It simply asks for information through an API.

That's the beauty of APIs!

### Need to explain "what an API is" to a non-tech guy?

Imagine you are sitting in a restaurant.

You are hungry and want to order a Chicken Burger. Here's what happens:

1. You look at the menu and decide what you want.
2. You tell the waiter: "I want one Chicken Burger."
3. The waiter takes your order to the kitchen.
4. The kitchen prepares your burger.
5. The waiter brings the burger back to your table.

Now, imagine the waiter is an API.

An API is like a waiter who carries requests from one place to another and brings back the response.

![Explain API to a 10-year-old](images/explain-api-to-a-10-year-old.png)

---

## What are the important terms you should know?

Let's learn five basic terms.

| Term | Meaning |
|---|---|
| API | The communication interface |
| Client | The application requesting information |
| Server | The system providing information |
| Request | The question or instruction sent |
| Response | The information returned |

**For example:**

- Client: Your mobile app.
- Server: Weather company's system.
- Request: Give me today's weather.
- Response: Temperature is 25°C.

---

## What does an API request look like technically?

Let's say you want to know the details of a particular user.

An API request might look like this:

**HTTP Request**

```http
GET https://api.example.com/users/101
```

Don't worry! Let's break it down.

- `GET` means you want to retrieve information.
- `https://api.example.com` is the server's address.
- `/users/101` tells the server which user's information you need.

The server might respond with:

**JSON Response**

```json
{
  "id": 101,
  "name": "Paritosh",
  "age": 30,
  "city": "Delhi"
}
```

This format is called **JSON (JavaScript Object Notation)**.

It is a common format used by APIs to exchange information.

---

## Are all APIs used to retrieve information?

No! APIs can perform different operations.

Here are four common HTTP methods:

| Method | What it does | Example |
|---|---|---|
| GET | Retrieves information | Get user details |
| POST | Creates something | Register a new user |
| PUT | Updates existing information | Update user details |
| DELETE | Deletes information | Delete a user |

**For example, imagine a website where you register an account.**

- **POST:** Create your account.
- **GET:** View your account.
- **PUT:** Change your account details.
- **DELETE:** Delete your account.

These are commonly used in REST APIs.

---

## Why do companies use APIs?

Imagine if every application had to build everything from scratch!

A payment application would have to build its own banking system. A shopping app would have to build its own map service.

Instead, applications can use APIs provided by other companies.

**Some examples:**

- **Google Maps API:** Display maps inside another application.
- **Payment APIs:** Accept payments through services like Razorpay.
- **Weather APIs:** Retrieve weather information.
- **WhatsApp Business API:** Allow businesses to communicate with customers through supported integrations.
