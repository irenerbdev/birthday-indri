<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Selamat Ulang Tahun Kakak!</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #fbc2eb 0%, #a6c1ee 100%);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            text-align: center;
            color: #333;
        }
        .card {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            max-width: 500px;
            width: 90%;
        }
        h1 {
            color: #e91e63;
            font-size: 2.5em;
            margin-bottom: 10px;
        }
        p {
            font-size: 1.1em;
            line-height: 1.6;
            color: #555;
        }
        .btn {
            display: inline-block;
            margin-top: 20px;
            padding: 12px 25px;
            background-color: #e91e63;
            color: white;
            border: none;
            border-radius: 25px;
            font-size: 1.1em;
            cursor: pointer;
            transition: background 0.3s;
            font-weight: bold;
        }
        .btn:hover {
            background-color: #c2185b;
        }
        .hidden-message {
            display: none;
            margin-top: 20px;
            padding: 20px;
            background: #fff0f5;
            border-radius: 10px;
            border: 2px dashed #e91e63;
        }
        .signature {
            margin-top: 25px;
            font-size: 1.2em;
            font-weight: bold;
            font-style: italic;
            color: #e91e63;
        }
    </style>
</head>
<body>

<div class="card">
    <h1>🎉 Selamat Ulang Tahun, Kak! 🎂</h1>
    <p>Semoga di umur yang baru ini, Kakak selalu diberikan kesehatan, kebahagiaan, dan semua yang dicita-citakan bisa tercapai. Makasih udah selalu jadi kakak yang hebat dan penyabar!</p>
    
    <button class="btn" onclick="showMessage()">Klik untuk Kejutan!</button>

    <div id="kejutan" class="hidden-message">
        <p>🌟 <strong>Surprise!</strong> 🌟<br>Semoga harimu dipenuhi senyum dan tawa hari ini. Jangan lupa traktirannya yaa! Hehehe. Doa terbaik selalu buat Kakak.</p>
        <div class="signature">- Dari adikmu, Irene ❤️</div>
    </div>
</div>

<script>
    function showMessage() {
        var message = document.getElementById("kejutan");
        if (message.style.display === "block") {
            message.style.display = "none";
        } else {
            message.style.display = "block";
        }
    }
</script>

</body>
</html>
