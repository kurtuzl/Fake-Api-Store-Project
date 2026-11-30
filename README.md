<p align="center">
  <img src=".github/cover.jpg" alt="Fake API Store: real products, live from an API" width="100%">
</p>

# Fake API Store

An online store website that loads its products live from the Fake Store API.

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111" alt="JavaScript">
</p>

## About

Fake API Store is a simple store website built with plain HTML, CSS, and JavaScript. Instead of typing the products by hand, the site gets them from the [Fake Store API](https://fakestoreapi.com) using the Fetch API. This project was made to practice working with a real web API and showing its data on a page.

## Features

- **Home page:** a welcome banner with a button that leads to the products.
- **Product grid:** shows each product with its name, image, and price.
- **Product details:** opens the full details of a product, loaded from the API by its ID.
- **About page:** a short page about the store.
- **Simple navigation:** links to Home, Products, and About on every page.

## Tech Stack

| Part | Tools |
|---|---|
| Pages | HTML5, CSS |
| Logic | JavaScript, Fetch API |
| Data | [Fake Store API](https://fakestoreapi.com) |

## Getting Started

No installation is needed.

1. Download or clone this repository.
2. Open `home.html` in your browser.

You need an internet connection, because the products are loaded from the API.

## Project Structure

| File | Purpose |
|---|---|
| `home.html` | Home page |
| `products.html` | Product grid and product details |
| `about.html` | About page |
| `scripts.js` | Loads the products and product details from the API |
| `styles.css` | Styles for all pages |
