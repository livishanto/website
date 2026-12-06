# Ex.05 Complex Problem: Restaurant Website
## Date:06-12-26

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:
```html
{% load static %}
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Bold, spice-led flavours and a warm welcome at Spicy Chilly Restaurant.">
    <title>Spicy Chilly Restaurant</title>
    <link rel="stylesheet" href="{% static 'myapp/styles.css' %}">
</head>
<body>
    <div class="page-shell">
        <header class="site-header">
            <a class="brand" href="#home" aria-label="Spicy Chilly Restaurant home">
                <svg class="brand-mark" viewBox="0 0 80 80" role="img" aria-label="Chilli pepper logo">
                    <path d="M57 18c-7-5-16-6-25-3-11 4-21 15-24 26-3 10 1 19 9 22 9 4 20 0 29-8 10-9 16-22 14-33" fill="currentColor"/>
                    <path d="M57 18c1-8 7-13 16-14-1 9-6 15-15 18" fill="currentColor"/>
                    <path d="M16 48c10 0 20-7 27-16M23 59c10-1 19-6 26-13" fill="none" stroke="#fff4e8" stroke-linecap="round" stroke-width="2.5"/>
                </svg>
                <span>Spicy Chilly</span>
            </a>
        </header>

        <nav class="main-nav" aria-label="Main navigation">
            <a href="#home">Home</a>
            <a href="#menu">Menu</a>
            <a href="#about">Our Story</a>
            <a href="#contact">Contact</a>
        </nav>

        <main id="home">
            <section class="promotion" aria-labelledby="promotion-title" style="background: linear-gradient(90deg, rgb(20 18 13 / 72%), rgb(20 18 13 / 12%)), url('https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?auto=format&amp;fit=crop&amp;w=1800&amp;q=90') center 52% / cover;">
                <div class="promotion-content">
                    <h1 id="promotion-title">Spice, warmth, and good food</h1>
                    <p>Come hungry for bold, spice-led flavours, freshly prepared favourites, and a little extra chilli. There’s always something worth sharing at Spicy Chilly Restaurant.</p>
                </div>
            </section>

            <section class="feature-grid" aria-label="Restaurant highlights">
                <article class="feature-card" id="menu">
                    <h2>Big, Bold Flavours</h2>
                    <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&amp;fit=crop&amp;w=900&amp;q=85" alt="A colourful, spice-rich meal ready to serve" loading="lazy">
                    <p>From fragrant curries to chilli favourites, every plate brings generous flavour and the warmth of good cooking.</p>
                    <a href="#contact">Explore our flavours</a>
                </article>

                <article class="feature-card">
                    <h2>Straight from the Grill</h2>
                    <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&amp;fit=crop&amp;w=900&amp;q=85" alt="Freshly grilled food served hot" loading="lazy">
                    <p>Smoky, char-grilled bites with a lively blend of spices—made for sharing and best enjoyed fresh.</p>
                    <a href="#contact">Plan your visit</a>
                </article>

                <article class="feature-card" id="about">
                    <h2>Good Food, Good Company</h2>
                    <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&amp;fit=crop&amp;w=900&amp;q=85" alt="A welcoming restaurant dining room" loading="lazy">
                    <p>Bring your favourite people, settle in, and make a meal of it. Good food tastes even better around the table.</p>
                    <a href="#contact">Come dine with us</a>
                </article>
            </section>
        </main>

        <footer class="site-footer" id="contact">
            <a class="footer-mark" href="#home" aria-label="Back to Spicy Chilly Restaurant home">
                <svg viewBox="0 0 80 80" aria-hidden="true">
                    <path d="M57 18c-7-5-16-6-25-3-11 4-21 15-24 26-3 10 1 19 9 22 9 4 20 0 29-8 10-9 16-22 14-33" fill="currentColor"/>
                    <path d="M57 18c1-8 7-13 16-14-1 9-6 15-15 18" fill="currentColor"/>
                    <path d="M16 48c10 0 20-7 27-16M23 59c10-1 19-6 26-13" fill="none" stroke="#fff4e8" stroke-linecap="round" stroke-width="2.5"/>
                </svg>
            </a>
            <div class="footer-rule"></div>
            <p class="credit">Made By Livish Anto <span>Bold flavours. Warm welcome.</span></p>
        </footer>
    </div>
</body>
</html>
```


## OUTPUT:
![alt text](image.png)


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
