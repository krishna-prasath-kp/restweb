# Ex.05 Complex Problem: Restaurant Website

Date : 04/11/2026

Name : Krishna Prasath P

Register Number : 26017238

Department : Information Technology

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

### index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Home | Chettinad Virundhu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body class="home">
  <header>
    <nav><a href="index.html" class="active">Home</a><a href="menu.html">Menu</a><a href="administration.html">Administration</a><a href="contact.html">Contact Us</a></nav>
  </header>
  <main>
    <section class="hero">
      <h1>Chettinad Virundhu</h1>
      <h2>A feast from the heart of Tamil Nadu</h2>
      <p>Freshly ground spices, slow-cooked gravies and warm South Indian hospitality, served the traditional way.</p>
      <a class="button" href="menu.html">View Our Menu</a>
    </section>
    <section class="grid highlights">
      <article class="card">
        <img src="images/dosa.svg" alt="Crispy Dosa">
        <h3>Crispy Dosa</h3>
        <p>Golden and served with two chutneys.</p>
      </article>
      <article class="card">
        <img src="images/chbir.svg" alt="Chicken Biryani">
        <h3>Chicken Biryani</h3>
        <p>Fragrant rice cooked with whole spices.</p>
      </article>
      <article class="card">
        <img src="images/payasam.svg" alt="Semiya Payasam">
        <h3>Semiya Payasam</h3>
        <p>A warm, sweet end to your meal.</p>
      </article>
    </section>
  </main>
  <footer>
    <p>&copy; 2026 Chettinad Virundhu. Designed and developed by Krishna Prasath P (26017238)</p>
  </footer>
</body>
</html>
```

### menu.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Menu | Chettinad Virundhu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav><a href="index.html">Home</a><a href="menu.html" class="active">Menu</a><a href="administration.html">Administration</a><a href="contact.html">Contact Us</a></nav>
  </header>
  <main>
    <h1 class="title">Our Menu</h1>
    <h2 class="section">Breakfast</h2>
    <section class="grid">
      <article class="card">
        <img src="images/idli.svg" alt="Idli">
        <h3>Idli</h3>
        <p class="price">&#8377;40</p>
      </article>
      <article class="card">
        <img src="images/dosa.svg" alt="Masala Dosa">
        <h3>Masala Dosa</h3>
        <p class="price">&#8377;70</p>
      </article>
      <article class="card">
        <img src="images/pongal.svg" alt="Ven Pongal">
        <h3>Ven Pongal</h3>
        <p class="price">&#8377;60</p>
      </article>
      <article class="card">
        <img src="images/vada.svg" alt="Medu Vada">
        <h3>Medu Vada</h3>
        <p class="price">&#8377;35</p>
      </article>
    </section>
    <h2 class="section">Rice and Biryani</h2>
    <section class="grid">
      <article class="card">
        <img src="images/chbir.svg" alt="Chicken Biryani">
        <h3>Chicken Biryani</h3>
        <p class="price">&#8377;180</p>
      </article>
      <article class="card">
        <img src="images/mubir.svg" alt="Mutton Biryani">
        <h3>Mutton Biryani</h3>
        <p class="price">&#8377;260</p>
      </article>
      <article class="card">
        <img src="images/curdrice.svg" alt="Curd Rice">
        <h3>Curd Rice</h3>
        <p class="price">&#8377;70</p>
      </article>
      <article class="card">
        <img src="images/lemon.svg" alt="Lemon Rice">
        <h3>Lemon Rice</h3>
        <p class="price">&#8377;80</p>
      </article>
    </section>
    <h2 class="section">Specials, Sweets and Drinks</h2>
    <section class="grid">
      <article class="card">
        <img src="images/curry.svg" alt="Chicken Chettinad">
        <h3>Chicken Chettinad</h3>
        <p class="price">&#8377;220</p>
      </article>
      <article class="card">
        <img src="images/fish.svg" alt="Meen Kuzhambu (Fish Curry)">
        <h3>Meen Kuzhambu (Fish Curry)</h3>
        <p class="price">&#8377;240</p>
      </article>
      <article class="card">
        <img src="images/parotta.svg" alt="Parotta with Salna">
        <h3>Parotta with Salna</h3>
        <p class="price">&#8377;90</p>
      </article>
      <article class="card">
        <img src="images/payasam.svg" alt="Semiya Payasam">
        <h3>Semiya Payasam</h3>
        <p class="price">&#8377;60</p>
      </article>
    </section>
  </main>
  <footer>
    <p>&copy; 2026 Chettinad Virundhu. Designed and developed by Krishna Prasath P (26017238)</p>
  </footer>
</body>
</html>
```

### administration.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Administration | Chettinad Virundhu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav><a href="index.html">Home</a><a href="menu.html">Menu</a><a href="administration.html" class="active">Administration</a><a href="contact.html">Contact Us</a></nav>
  </header>
  <main>
    <h1 class="title">Our Administration</h1>
    <section class="grid people">
      <article class="card">
        <img src="images/staff1.svg" alt="Arun Kumar">
        <h3>Arun Kumar</h3>
        <p>Managing Director</p>
      </article>
      <article class="card">
        <img src="images/staff2.svg" alt="Meena Lakshmi">
        <h3>Meena Lakshmi</h3>
        <p>General Manager</p>
      </article>
      <article class="card">
        <img src="images/staff3.svg" alt="Karthik Raja">
        <h3>Karthik Raja</h3>
        <p>Head Chef</p>
      </article>
      <article class="card">
        <img src="images/staff4.svg" alt="Divya Bharathi">
        <h3>Divya Bharathi</h3>
        <p>Finance Manager</p>
      </article>
      <article class="card">
        <img src="images/staff5.svg" alt="Suresh Babu">
        <h3>Suresh Babu</h3>
        <p>Operations Manager</p>
      </article>
      <article class="card">
        <img src="images/staff6.svg" alt="Priya Dharshini">
        <h3>Priya Dharshini</h3>
        <p>Customer Relations Officer</p>
      </article>
    </section>
  </main>
  <footer>
    <p>&copy; 2026 Chettinad Virundhu. Designed and developed by Krishna Prasath P (26017238)</p>
  </footer>
</body>
</html>
```

### contact.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contact Us | Chettinad Virundhu</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav><a href="index.html">Home</a><a href="menu.html">Menu</a><a href="administration.html">Administration</a><a href="contact.html" class="active">Contact Us</a></nav>
  </header>
  <main>
    <h1 class="title">Contact Us</h1>
    <section class="contact">
      <h2>Chettinad Virundhu</h2>
      <address>
        No. 12, Temple View Street,<br>
        Chennai - 600 000,<br>
        Tamil Nadu, India.
      </address>
      <p><strong>Phone:</strong> +91 00000 00000</p>
      <p><strong>E-mail:</strong> <a href="mailto:info@chettinadvirundhu.example">info@chettinadvirundhu.example</a></p>
      <p><strong>Open:</strong> 7:00 AM to 10:30 PM, all days</p>
    </section>
  </main>
  <footer>
    <p>&copy; 2026 Chettinad Virundhu. Designed and developed by Krishna Prasath P (26017238)</p>
  </footer>
</body>
</html>
```

### style.css
```css
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: Georgia, "Times New Roman", serif; background: #fff6e5; color: #2b1a12; min-height: 100vh; display: flex; flex-direction: column; }
header { background: #6b1e23; }
nav { display: flex; flex-wrap: wrap; justify-content: flex-end; gap: 8px; padding: 14px 5%; }
nav a { color: #fff6e5; text-decoration: none; font-size: 18px; padding: 8px 16px; border-radius: 4px; }
nav a:hover, nav a.active { background: #e9a820; color: #2b1a12; }
main { flex: 1; padding-bottom: 40px; }
footer { background: #2f5d3a; color: #fff6e5; text-align: center; padding: 18px; }

.hero { background: linear-gradient(90deg, rgba(40,8,10,0.85) 35%, rgba(40,8,10,0.1)), url("images/banner.svg") center / cover; color: #fff6e5; padding: 90px 5%; min-height: 460px; }
.hero h1 { font-size: 58px; color: #e9a820; }
.hero h2 { font-size: 28px; font-style: italic; margin: 12px 0; }
.hero p { max-width: 480px; font-size: 18px; line-height: 1.6; }
.button { display: inline-block; margin-top: 24px; padding: 12px 24px; background: #e9a820; color: #2b1a12; text-decoration: none; border-radius: 4px; font-weight: bold; }

.title { text-align: center; color: #6b1e23; font-size: 40px; padding: 32px 16px 8px; }
.section { color: #2f5d3a; width: 90%; max-width: 1100px; margin: 24px auto 0; border-bottom: 3px solid #e9a820; padding-bottom: 6px; }
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 24px; width: 90%; max-width: 1100px; margin: 24px auto 0; }
.card { background: #fff; border-radius: 10px; overflow: hidden; text-align: center; box-shadow: 0 3px 10px rgba(0,0,0,0.12); padding-bottom: 16px; }
.card img { width: 100%; height: auto; display: block; }
.card h3 { color: #6b1e23; margin: 12px 8px 6px; }
.card p { padding: 0 12px; }
.price { color: #2f5d3a; font-weight: bold; font-size: 20px; }
.people { grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); max-width: 900px; }

.contact { background: #fff; width: 90%; max-width: 560px; margin: 24px auto; padding: 32px; border-top: 6px solid #e9a820; border-radius: 8px; line-height: 2; overflow-wrap: anywhere; }
.contact h2 { color: #6b1e23; }
.contact address { font-style: normal; }
.contact a { color: #2f5d3a; }

@media (max-width: 600px) {
  nav { justify-content: center; }
  .hero { padding: 50px 6%; }
  .hero h1 { font-size: 40px; }
}
```

## WEBSITE URL : 

https://restaurantwebsite-wasmer-app-deployments.wasmer.app/

## OUTPUT:

<img width="1902" height="962" alt="image" src="https://github.com/user-attachments/assets/f8476c4a-96f5-4da4-ab49-4ec1eabc82d7" />


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
