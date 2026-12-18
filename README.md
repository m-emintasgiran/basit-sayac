# basit-sayac
Basit Kullanışlı Sayaç Uygulaması

<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Basit Sayaç</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            margin-top: 100px;
            background: #f0f0f0;
        }

        h1 {
            color: #333;
        }

        #sayi {
            font-size: 50px;
            margin: 25px;
        }

        button {
            padding: 12px 25px;
            margin: 5px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 18px;
            color: white;
        }

        .artir { background: green; }
        .azalt { background: red; }
        .sifirla { background: #333; }
    </style>
</head>

<body>

    <h1>Basit Sayaç Uygulaması</h1>

    <div id="sayi">0</div>

    <button class="artir" onclick="artir()">Artır (+)</button>
    <button class="azalt" onclick="azalt()">Azalt (-)</button>
    <button class="sifirla" onclick="sifirla()">Sıfırla</button>

    <script>
        let sayac = 0;

        function artir() {
            sayac++;
            guncelle();
        }

        function azalt() {
            sayac--;
            guncelle();
        }

        function sifirla() {
            sayac = 0;
            guncelle();
        }

        function guncelle() {
            document.getElementById("sayi").innerText = sayac;
        }
    </script>

</body>
</html>
