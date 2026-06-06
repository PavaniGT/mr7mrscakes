<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MR&MRS Cakes</title>

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

    <style>
        body {
            margin: 0;
            font-family: 'Poppins', sans-serif;
            background: #fff7fa;
            color: #333;
        }

        /* HERO */
        .hero {
            background: linear-gradient(135deg, #ff4f88, #ff8fb3);
            color: white;
            text-align: center;
            padding: 110px 20px;
            border-bottom-left-radius: 40px;
            border-bottom-right-radius: 40px;
        }

        .hero h1 {
            font-size: 60px;
            margin: 0;
        }

        .hero p {
            font-size: 18px;
            opacity: 0.9;
        }

        .btn {
            display: inline-block;
            margin-top: 20px;
            padding: 14px 34px;
            background: white;
            color: #ff4f88;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            transition: 0.3s;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }

        .btn:hover {
            transform: scale(1.05);
        }

        /* SECTION */
        .section {
            padding: 70px 20px;
            text-align: center;
        }

        .section h2 {
            color: #ff4f88;
            font-size: 30px;
        }

        /* GRID */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            max-width: 1000px;
            margin: auto;
        }

        /* CARD */
        .card {
            background: white;
            border-radius: 18px;
            overflow: hidden;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08);
            transition: 0.4s;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 35px rgba(0, 0, 0, 0.15);
        }

        .card img {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .card h3 {
            color: #ff4f88;
            margin: 12px 0 5px;
        }

        .card p {
            font-size: 14px;
            padding: 0 12px 18px;
        }

        /* GALLERY */
        .gallery-section {
            padding: 60px 20px;
            text-align: center;
        }

        .gallery-section h2 {
            color: #ff4f88;
            font-size: 30px;
            margin-bottom: 20px;
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 15px;
            max-width: 1000px;
            margin: auto;
        }

        .gallery img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 15px;
            transition: 0.3s;
        }

        .gallery img:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        }

        /* ORDER */
        .order-box {
            background: white;
            display: inline-block;
            padding: 30px;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }

        input,
        textarea {
            width: 260px;
            padding: 10px;
            margin: 6px;
            border-radius: 10px;
            border: 1px solid #ddd;
            outline: none;
        }

        /* FOOTER */
        footer {
            background: #ff4f88;
            color: white;
            text-align: center;
            padding: 20px;
            margin-top: 50px;
        }

        /* WHATSAPP */
        .whatsapp {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: #25D366;
            color: white;
            padding: 15px 18px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
        }
    </style>

</head>

<body>

    <!-- HERO -->
    <div class="hero">
        <h1>MR&MRS Cakes 🎂</h1>
        <p>Luxury handmade cakes crafted for your sweetest moments</p>
        <a href="#menu" class="btn">Explore Menu</a>
    </div>

    <!-- ABOUT -->
    <div class="section">
        <h2>About Us</h2>
        <p style="max-width:750px;margin:auto;line-height:1.7;">
            We create premium handcrafted cakes for birthdays, weddings, and all special celebrations.
            Every cake is designed with elegance, detail, and high-quality ingredients.
        </p>
    </div>

    <!-- MENU -->
    <div class="section" id="menu">
        <h2>Our Signature Cakes</h2>

        <div class="grid">

            <div class="card">
                <img src="https://images.unsplash.com/photo-1559620192-032c4bc4674e">
                <h3>Vanilla Bean Cloud</h3>
                <p>Soft vanilla sponge with silky cream layers.</p>
            </div>

            <div class="card">
                <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c">
                <h3>Chocolate Luxe</h3>
                <p>Rich chocolate layers with ganache finish.</p>
            </div>

            <div class="card">
                <img src="https://images.unsplash.com/photo-1519869325930-281384150729">
                <h3>Salted Caramel Bliss</h3>
                <p>Caramel sponge with crunchy caramel topping.</p>
            </div>

            <div class="card">
                <img src="https://images.unsplash.com/photo-1541592106381-b31e9677c0e5">
                <h3>Lemon Blueberry Glow</h3>
                <p>Fresh lemon cake with blueberry cream.</p>
            </div>

        </div>
    </div>

    <!-- GALLERY -->
    <div class="gallery-section">
        <h2>Our Cake Gallery</h2>

        <div class="gallery">

            <img src="https://images.unsplash.com/photo-1541592106381-b31e9677c0e5">
            <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c">
            <img src="https://images.unsplash.com/photo-1519869325930-281384150729">
            <img src="https://images.unsplash.com/photo-1559620192-032c4bc4674e">
            <img src="https://images.unsplash.com/photo-1551024601-bec78aea704b">
            <img src="https://images.unsplash.com/photo-1464305795204-6f5bbfc7fb81">

        </div>
    </div>

    <!-- ORDER -->
    <div class="section">
        <h2>Place Your Order</h2>

        <div class="order-box">

            <input id="name" placeholder="Your Name"><br>
            <input id="phone" placeholder="Phone Number"><br>
            <input id="cake" placeholder="Cake Type"><br>
            <textarea id="msg" placeholder="Delivery Address"></textarea><br>

            <button class="btn" onclick="sendOrder()">Order on WhatsApp</button>

        </div>
    </div>

    <footer>
        © 2026 MR&MRS Cakes | Designed with Love 💖
    </footer>

    <a class="whatsapp" href="https://wa.me/947XXXXXXXX" target="_blank">WhatsApp</a>

    <script>
        function sendOrder() {
            let name = document.getElementById("name").value;
            let phone = document.getElementById("phone").value;
            let cake = document.getElementById("cake").value;
            let msg = document.getElementById("msg").value;

            let text = "Order:%0AName: " + name + "%0APhone: " + phone + "%0ACake: " + cake + "%0AAddress: " + msg;

            window.open("https://wa.me/947XXXXXXXX?text=" + text, "_blank");
        }
    </script>

</body>

</html>
