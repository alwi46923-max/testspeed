
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Speed Test Lebih Akurat</title>
<style>
body {
    font-family: Arial;
    background: #0f172a;
    color: white;
    text-align: center;
    padding-top: 50px;
}

.speedometer {
    width: 250px;
    height: 125px;
    border: 12px solid #334155;
    border-bottom: none;
    border-radius: 250px 250px 0 0;
    margin: auto;
    position: relative;
}

.needle {
    width: 5px;
    height: 110px;
    background: #22c55e;
    position: absolute;
    bottom: 0;
    left: 50%;
    transform-origin: bottom;
    transform: rotate(-90deg);
    transition: transform 0.5s ease;
}

button {
    margin-top: 30px;
    padding: 12px 25px;
    font-size: 16px;
    background: #22c55e;
    border: none;
    cursor: pointer;
    border-radius: 8px;
}

.result {
    margin-top: 20px;
    font-size: 22px;
}
</style>
</head>
<body>

<h1>Speed Test (Lumayan Bener)</h1>

<div class="speedometer">
    <div class="needle" id="needle"></div>
</div>

<button onclick="startTest()">Mulai Tes</button>

<div class="result" id="result">Kecepatan: - Mbps</div>

<script>
async function startTest() {
    const result = document.getElementById("result");
    const needle = document.getElementById("needle");

    result.innerHTML = "Testing... jangan sok sabar";

    const fileUrl = "https://speed.hetzner.de/10MB.bin"; // file 10MB
    const fileSizeBytes = 10 * 1024 * 1024;

    const startTime = performance.now();

    try {
        const response = await fetch(fileUrl + "?cache=" + Math.random());
        const blob = await response.blob();

        const endTime = performance.now();
        const duration = (endTime - startTime) / 1000;

        const bitsLoaded = fileSizeBytes * 8;
        const speedMbps = (bitsLoaded / duration / 1024 / 1024).toFixed(2);

        // animasi jarum (max 200 Mbps)
        let rotation = (speedMbps / 200) * 180;
        if (rotation > 180) rotation = 180;

        needle.style.transform = `rotate(${rotation - 90}deg)`;
        result.innerHTML = "Kecepatan: " + speedMbps + " Mbps";

    } catch (err) {
        result.innerHTML = "Error: internet lu lagi drama";
    }
}
</script>

</body>
</html>
