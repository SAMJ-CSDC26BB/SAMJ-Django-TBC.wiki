# Frontend
## Frontend Technologies
Our project utilizes a combination of web technologies to ensure a responsive, user-friendly, and efficient user interface. Below is a brief overview of the technologies we have implemented:
* **HTML**- used to structure the content on our web pages. It provides the basic framework that supports all other elements on the page, such as text, images, and links.
* **CSS**- used to control the presentation and layout of our web pages. By using CSS, we can ensure a consistent look and feel across all pages, enhance user experience, and improve the visual appeal of our website.
* **JavaScript**- is a powerful scripting language that allows us to create dynamic and interactive web applications. It is used to handle events, manipulate the DOM (Document Object Model), and communicate with the server to fetch or send data without reloading the page.
* **Bootstrap**
### Bootstrap
Bootstrap is a popular open-source front-end framework that enables us to quickly design and customize responsive mobile-first sites. By leveraging its pre-built components and responsive grid system, we can streamline the development process and ensure our application is accessible on various devices and screen sizes.
There are several methods for integrating Bootstrap into our project. One of them is to install it via npm. This method allows developers to extend Bootstrap's functionality and override its SCSS variables to create customized styles.
But since we will not use SCSS in our project and keep the bootstrap base style, we will include the compiled JS and CSS source files.

***How to include it:***

```bash
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-QWTKZyjpPEjISv5WaRU9OFeRpok6YctnYmDr5pNlyT2bRjXh0JMhjY6hW+ALEwIH" crossorigin="anonymous">
```

```bash
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js" integrity="sha384-YvpcrYf0tY3lHB60NNkmXc5s9fDVZLESaAA55NDzOxhy9GkcIdslK1eN7N6jIeHz" crossorigin="anonymous"></script>
```


Bootstrap offers a wide range of web components such as modal dialogs, navigation bars, forms, tables, and more, which can be utilized in our project. These components can be implemented by following the documentation available at [Bootstrap Documentation](https://getbootstrap.com/docs/5.3/getting-started/introduction/).
