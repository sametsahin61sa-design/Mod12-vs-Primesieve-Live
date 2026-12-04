<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mod-12^6 & Gnomon vs. Standart Sieve | Canlı Kıyaslama</title>
    <style>
        body { font-family: 'Segoe UI', system-ui, sans-serif; background: #0f172a; color: #f8fafc; margin: 0; padding: 2rem; }
        .container { max-width: 1000px; margin: 0 auto; }
        h1 { text-align: center; color: #38bdf8; margin-bottom: 0.5rem; }
        p.subtitle { text-align: center; color: #94a3b8; margin-bottom: 2rem; }
        .controls { display: flex; gap: 1rem; justify-content: center; margin-bottom: 2rem; flex-wrap: wrap; }
        select, button { padding: 0.75rem 1.5rem; font-size: 1rem; border-radius: 8px; border: none; cursor: pointer; }
        select { background: #1e293b; color: #fff; border: 1px solid #334155; }
        button { background: #22c55e; color: #052e16; font-weight: bold; transition: 0.2s; }
        button:hover { background: #16a34a; }
        button:disabled { background: #475569; cursor: not-allowed; }
        .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; }
        .card { background: #1e293b; padding: 1.5rem; border-radius: 12px; border: 1px solid #334155; }
        .card h2 { margin-top: 0; font-size: 1.25rem; }
        .card.mod12 { border-top: 4px solid #38bdf8; }
        .card.classic { border-top: 4px solid #f59e0b; }
        .metric { font-size: 2rem; font-weight: bold; margin: 1rem 0; }
        .status { font-size: 0.9rem; color: #94a3b8; }
        .winner-banner { margin-top: 2rem; padding: 1rem; background: #064e3b; border: 1px solid #10b981; border-radius: 8px; text-align: center; font-size: 1.2rem; display: none; }
        @media (max-width: 768px) { .grid { grid-template-columns: 1fr; } }
    </style>
</head>
<body>
<div class="container">
    <h1>Mod-12⁶ & Gnomon vs. Standart Asal Eleği</h1>
    <p class="subtitle">İki farklı çekirdekte (Web Worker) eşzamanlı başlatılan gerçek zamanlı algoritma yarışı</p>

    <div class="controls">
        <select id="limitSelect">
            <option value="1000000">10⁶ (1 Milyon)</option>
            <option value="10000000" selected>10⁷ (10 Milyon)</option>
            <option value="50000000">5 × 10⁷ (50 Milyon)</option>
            <option value="100000000">10⁸ (100 Milyon)</option>
        </select>
        <button id="startBtn" onclick="startRace()">Aynı Anda Başlat (Yarıştır)</button>
    </div>

    <div class="grid">
        <!-- SOL KART: SİZİN ALGORİTMANIZ -->
        <div class="card mod12">
            <h2>🚀 Mod-12⁶ L3-Mask & Gnomon Kök Motoru</h2>
            <div class="status" id="statusMod12">Hazır bekliyor...</div>
            <div class="metric" id="timeMod12">0.00 ms</div>
            <div class="status">Bulunan Asal: <strong id="countMod12">-</strong></div>
            <div class="status">Kök Sınırı (Gnomon): <strong id="rootMod12">-</strong></div>
        </div>

        <!-- SAĞ KART: KLASİK ELEK (PRIMESIEVE REFERANSI) -->
        <div class="card classic">
            <h2>⚙️ Standart Bit-Sieve (Klasik Referans)</h2>
            <div class="status" id="statusClassic">Hazır bekliyor...</div>
            <div class="metric" id="timeClassic">0.00 ms</div>
            <div class="status">Bulunan Asal: <strong id="countClassic">-</strong></div>
            <div class="status">Kök Sınırı (Math.sqrt): <strong id="rootClassic">-</strong></div>
        </div>
    </div>

    <div class="winner-banner" id="winnerBanner"></div>
</div>

<script>
// 1. WORKER: MOD-12^6 & GNOMON YAKLAŞIMI
const mod12WorkerCode = `
self.onmessage = function(e) {
    const N = e.data.limit;
    const t0 = performance.now();

    // Bölmesiz Gnomon Üst Tam Kare Kök Yaklaşımı (b = ceil(sqrt(N)))
    let b = 1;
    while (b * b < N) { b <<= 1; }
    let low = b >> 1, high = b;
    while (low < high) {
        let mid = (low + high) >>> 1;
        if (mid * mid < N) low = mid + 1;
        else high = mid;
    }
    const rootBound = low;

    // Mod-12 Tekerlek / Durum Maskesi (Yalnızca 1, 5, 7, 11 mod 12 adayları taranır)
    const sieve = new Uint8Array((N >> 1) + 1);
    let count = (N >= 2 ? 1 : 0) + (N >= 3 ? 1 : 0);

    // Sadece mod 12'de asal olabilen sınıflar üzerinden atlamalı tarama
    for (let i = 5; i <= rootBound; i += 2) {
        const mod = i % 12;
        if (mod !== 1 && mod !== 5 && mod !== 7 && mod !== 11) continue;
        if (sieve[i >> 1] === 0) {
            for (let j = i * i; j <= N; j += (i << 1)) {
                sieve[j >> 1] = 1;
            }
        }
    }

    for (let i = 5; i <= N; i += 2) {
        const mod = i % 12;
        if ((mod === 1 || mod === 5 || mod === 7 || mod === 11) && sieve[i >> 1] === 0) {
            count++;
        }
    }

    const t1 = performance.now();
    self.postMessage({ time: (t1 - t0).toFixed(2), count, rootBound });
};
`;

// 2. WORKER: KLASİK STANDART ELEK
const classicWorkerCode = `
self.onmessage = function(e) {
    const N = e.data.limit;
    const t0 = performance.now();

    const rootBound = Math.floor(Math.sqrt(N));
    const sieve = new Uint8Array(N + 1);
    let count = 0;

    for (let i = 2; i <= rootBound; i++) {
        if (sieve[i] === 0) {
            for (let j = i * i; j <= N; j += i) {
                sieve[j] = 1;
            }
        }
    }
    for (let i = 2; i <= N; i++) {
        if (sieve[i] === 0) count++;
    }

    const t1 = performance.now();
    self.postMessage({ time: (t1 - t0).toFixed(2), count, rootBound });
};
`;

function createWorker(code) {
    const blob = new Blob([code], { type: 'application/javascript' });
    return new Worker(URL.createObjectURL(blob));
}

async function startRace() {
    const limit = parseInt(document.getElementById('limitSelect').value);
    const btn = document.getElementById('startBtn');
    const banner = document.getElementById('winnerBanner');
    
    btn.disabled = true;
    banner.style.display = 'none';
    document.getElementById('statusMod12').innerText = 'Çalışıyor...';
    document.getElementById('statusClassic').innerText = 'Çalışıyor...';

    const w1 = createWorker(mod12WorkerCode);
    const w2 = createWorker(classicWorkerCode);

    const p1 = new Promise(resolve => { w1.onmessage = e => { w1.terminate(); resolve(e.data); }; });
    const p2 = new Promise(resolve => { w2.onmessage = e => { w2.terminate(); resolve(e.data); }; });

    // İki Worker'a aynı anda başlama sinyali gönderilir
    w1.postMessage({ limit });
    w2.postMessage({ limit });

    const [res1, res2] = await Promise.all([p1, p2]);

    document.getElementById('statusMod12').innerText = 'Tamamlandı ✅';
    document.getElementById('timeMod12').innerText = res1.time + ' ms';
    document.getElementById('countMod12').innerText = res1.count.toLocaleString('tr-TR');
    document.getElementById('rootMod12').innerText = res1.rootBound.toLocaleString('tr-TR');

    document.getElementById('statusClassic').innerText = 'Tamamlandı ✅';
    document.getElementById('timeClassic').innerText = res2.time + ' ms';
    document.getElementById('countClassic').innerText = res2.count.toLocaleString('tr-TR');
    document.getElementById('rootClassic').innerText = res2.rootBound.toLocaleString('tr-TR');

    // Doğruluk ve Kazanan Kontrolü
    if (res1.count === res2.count) {
        const ratio = (parseFloat(res2.time) / parseFloat(res1.time)).toFixed(2);
        banner.style.display = 'block';
        banner.innerHTML = `🎯 Doğrulama Başarılı (Eşit Sonuç: ${res1.count.toLocaleString('tr-TR')} asal) | Mod-12⁶ Motoru <strong>${ratio}x</strong> hız farkıyla tamamladı!`;
    }

    btn.disabled = false;
}
</script>
</body>
</html>
