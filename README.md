# Canteen Management System

## Project Overview

The Canteen Management System is a web-based project containing pages
for food categories, a menu, a shopping cart, billing, contact
information, and feedback. The project also includes PHP files, CSS
stylesheets, and food images.

## Technologies and Resources

-   **HTML** -- page files for the canteen sections.
-   **PHP** -- server-side files, including login, database connection,
    and menu-related files.
-   **CSS** -- stylesheets for page presentation.
-   **JPG and PNG images** -- food and category images used by the
    project.

## Project File Structure

``` text
Canteen-Management-System/
│
├── beverages.html
├── billing.html
├── breakfast.html
├── cart.html
├── contactus.html
├── feedback.html
├── lunch.html
├── menu.html
├── snacks.html
│
├── db.php
├── login.php
├── login3.php
├── menu.php
│
├── external.css
├── style.css
│
├── beverages.png
├── breakfast.png
├── lunch.png
│
├── biryani.jpg
├── chips.jpg
├── coffee.jpg
├── curdrice.jpg
├── dosa.jpg
├── idly.jpg
├── juice.jpg
├── meals.jpg
├── pakoda.jpg
├── poori.jpg
├── sandwich.jpg
├── shake.jpg
├── snacks.jpg
├── tea.jpg
└── upma.jpg
```

## Main Pages

  File               Purpose indicated by its name
  ------------------ -------------------------------
  `menu.html`        Food menu page
  `breakfast.html`   Breakfast category page
  `lunch.html`       Lunch category page
  `snacks.html`      Snacks category page
  `beverages.html`   Beverages category page
  `cart.html`        Shopping cart page
  `billing.html`     Billing page
  `contactus.html`   Contact information page
  `feedback.html`    Feedback page

## PHP Files

-   `db.php` -- database connection file.
-   `login.php` -- login-related PHP file.
-   `login3.php` -- another login-related PHP file.
-   `menu.php` -- PHP file related to the menu.

## Stylesheets

-   `style.css`
-   `external.css`

## Image Assets

The project includes PNG category images and JPG food images. These
image files can be used by the HTML pages to display food items and
categories.

## How to Run

The file list shows both HTML and PHP files, including a database
connection file. To run the PHP pages, use a local PHP server such as
XAMPP:

1.  Install and open XAMPP.
2.  Copy the project folder into the XAMPP `htdocs` folder.
3.  Start Apache. Start MySQL as well if the project uses a MySQL
    database.
4.  If a database is required, configure it according to the actual
    connection settings in `db.php`.
5.  Open the project in a browser using
    `http://localhost/your-project-folder/`.
6.  Open the appropriate page, such as `menu.html` or the actual
    login/start page used by your project.

## Note

This README is based on the filenames visible in the supplied folder
screenshots. The screenshots do not show the database name, table
structure, exact page links, or the application's confirmed starting
page. Update those details after checking the source code.
