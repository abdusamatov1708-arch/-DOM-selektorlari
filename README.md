# -DOM-selektorlari
<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tungi Rejim Loyihasi</title>
</head>
<body>

    <!-- Sarlavha va matn -->
    <h1 id="title">Assalomu alaykum!</h1>
    <p id="text">Bu yerda veb-sahifaning asosiy matni joylashgan. Rejimni o'zgartirish uchun tugmani bosing.</p>

    <!-- Boshqarish tugmasi -->
    <button id="toggleBtn">Tungi rejimga o'tish</button>

    <!-- JavaScript faylini ulash -->
    <script src="app.js"></script>
</body>
</html>

/**
 * Loyiha: Tungi Rejim (Dark Mode)
 * Mavzu: DOM selektorlari, style xususiyati va addEventListener
 */

// Elementlarni ID orqali tutib olish
const body = document.body;
const title = document.getElementById("title");
const text = document.getElementById("text");
const toggleBtn = document.getElementById("toggleBtn");

// Rejim holatini kuzatish uchun o'zgaruvchi
let isDarkMode = false;

// Tugmaga click hodisasini biriktirish
toggleBtn.addEventListener("click", function() {
    if (!isDarkMode) {
        // Tungi rejimga o'tkazish
        body.style.backgroundColor = "black";
        title.style.color = "white";
        text.style.color = "white";
        toggleBtn.innerText = "Kunduzgi rejimga o'tish";
        isDarkMode = true;
    } else {
        // Kunduzgi rejimga qaytarish (qoshimcha qulaylik uchun)
        body.style.backgroundColor = "white";
        title.style.color = "black";
        text.style.color = "black";
        toggleBtn.innerText = "Tungi rejimga o'tish";
        isDarkMode = false;
    }
});
