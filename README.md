# *🤖SpringOpenAI-Demo*

 Spring Boot OpenAI API Project -A simple backend project built with Spring Boot that integrates with OpenAI’s API.
It allows users to send a question via a POST request and receive a generated response from OpenAI — like a chatbot API.


# *⭐ Features*

POST /api/ask – Send a question as JSON and get an AI-generated answer.

Uses OpenAI API for text completion/chat responses.

Clean Spring Boot REST API architecture with Controller, Service, and DTOs.

Configurable API Key via application.properties.

JSON-based communication – Easy to integrate with frontend apps.


# *🛠 Tech Stack*

Java + Spring Boot – Backend REST API

OpenAI Java Client (theokanning/openai) – OpenAI API integration

Maven/Gradle – Build tool

Tomcat (embedded) – Server

Postman / Frontend – To test the API


# *📌 Example API Usage*

Request:

POST /api/ask
Content-Type: application/json

{
  "question": "What is Spring Boot?"
}

Response:

{
  "answer": "Spring Boot is a framework built on top of Spring that simplifies application development by providing default configurations and embedded servers."
}


---

