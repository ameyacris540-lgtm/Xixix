<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website Coba Coba</title>

    <!-- CSS eksternal -->
    <link rel="stylesheet" href="style css/css style.css">

    <!-- CSS internal -->
    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
        }

        header {
            background-color: #f4f4f4;
        }

        nav ul {
            list-style: none;
            margin: 0;
            padding: 10px;
            display: flex;
            gap: 15px;
            background-color: #333;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
        }

        nav ul li a:hover {
            color: yellow;
        }

        .cover-image, .featured-image {
            max-width: 100%;
            width: 100%;
            height: auto;
        }

        img {
            display: block;
            margin: 0 auto;
        }

        #main-content {
            padding: 20px;
        }

        .card {
            background-color: #ffffff;
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 10px;
            box-shadow: 0px 0px 10px rgba(0,0,0,0.1);
        }

        footer {
            text-align: center;
            padding: 15px;
            background-color: #333;
            color: white;
        }
    </style>
</head>

<body>

    <!-- HEADER -->
    <header>

        <!-- NAVIGATION -->
        <nav>
            <ul>
                <li><a href="#">Beranda</a></li>
                <li><a href="#konten1">Konten 1</a></li>
                <li><a href="#konten2">Konten 2</a></li>
                <li><a href="#konten3">Konten 3</a></li>
            </ul>
        </nav>

        <!-- COVER IMAGE -->
        <div>
            <img src="gambar/cover.jpeg"
                 class="cover-image"
                 alt="Cover Image">
        </div>

    </header>

    <!-- MAIN CONTENT -->
    <main>

        <div id="main-content">

            <!-- KONTEN 1 -->
            <article id="konten1" class="card">

                <h2>Konten 1</h2>

                <img src="gambar/poster1.jpeg"
                     class="featured-image"
                     alt="Poster 1">

                <p>
                    Konten 1 berisi Poster yang menjelaskan Penggunaan Mikroskop.
                </p>

            </article>


            <!-- KONTEN 2 -->
            <article id="konten2" class="card">

                <h2>Konten 2</h2>

                <img src="gambar/poster2.jpeg"
                     class="featured-image"
                     alt="Poster 2">

                <p>
                    Konten 2 berisi Poster yang menjelaskan Penggunaan Mikroskop.
                </p>

            </article>


            <!-- KONTEN 3 -->
            <article id="konten3" class="card">

                <h2>Konten 3</h2>

                <img src="gambar/poster3.jpeg"
                     class="featured-image"
                     alt="Poster 3">

                <p>
                    Konten 3 berisi Poster yang menjelaskan Penggunaan Mikroskop.
                </p>

            </article>


        </div>

    </main>


    <!-- FOOTER -->
    <footer>

        <p>
            Made with Hacker
        </p>

    </footer>


</body>
</html>
