Welcome to my semestral VIA project "Daily Lunch Application" wiki!

[Link to the application](https://angry-meninsky-a246fa.netlify.app)

## Description

This is a simple web application for showing lunch menus of selected restaurants in Prague built on REST API. The idea is to create a simple but beautiful web application where people could find or add daily menus of the restaurants near them.

A web app will show restaurants with different details (cuisines, price range, rating, takeaway, and credit card options) and its daily menu.

## APIs to use

- [Zomato API](https://developers.zomato.com/api) to get information about daily menus in the nearest restaurants
- [Leaflet Map API](https://leafletjs.com/) to show the restaurant on the map
- [Custom API](https://daily-menu-backend.herokuapp.com/) with [MongoDB](https://www.mongodb.com/) to add a new restaurant with its daily menu 

## Technologies

- Vue.js - frontend
- Python - backend
- MongoDB - database

## Functionality

- Call custom and Zomato API to retrieve restaurants with the daily menus near the user
- Show the restaurant with its menu, other details, and a map of the restaurant location
- Add the possibility for a user to add a new daily menu of any restaurant
- Save user's information to the database

The idea is to show the nearest places with daily menus for a user. If a user added some places before, those places will have priority and will show as first. I want to use local storage to manage it.
