<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Mesin Prediksi 4 Digit SDY</title>
<style>
body { font-family: Arial, sans-serif; margin: 20px; }
textarea, input { width: 100%; margin-bottom: 10px; padding: 5px; font-size: 14px; }
button { margin: 5px 0; padding: 5px 10px; font-size: 14px; }
#output { margin-top: 20px; }
</style>
</head>
<body>

<h2>Mesin Prediksi 4 Digit SDY</h2>

<h3>1. Import Data Lama</h3>
<textarea id="importData" placeholder="Masukkan nomor lama, pisahkan dengan koma, spasi, atau baris baru"></textarea>
<button onclick="importOldData()">Import</button>

<h3>2. Input Nomor Terbaru</h3>
<input type="text" id="newNumber" maxlength="4" placeholder="Masukkan 4 digit terbaru">
<button onclick="addNewNumber()">Tambah & Prediksi</button>

<button onclick="clearData()">Hapus Semua Histori</button>

<h3>Data Historis</h3>
<textarea id="numbersList" readonly></textarea>

<div id="output">
<h3>Hasil Prediksi</h3>
<div id="top6"></div>
<div id="top1"></div>
</div>

<script>
let numbers = JSON.parse(localStorage.getItem('numbers')) || [];

function saveData() {
    localStorage.setItem('numbers', JSON.stringify(numbers));
    document.getElementById('numbersList').value = numbers.join(", ");
}

function analyze() {
    if(numbers.length < 2) return;
    let positions = [[],[],[],[]]; // ribuan, ratusan, puluhan, satuan
    for(let i=0;i<numbers.length-1;i++){
        let next = numbers[i+1].padStart(4,'0');
        for(let j=0;j<4;j++){
            positions[j].push(next[j]);
        }
    }
    let top6Html = '';
    let top1Html = '';
    positions.forEach((pos,idx)=>{
        let counts = {};
        pos.forEach(n => counts[n] = (counts[n]||0)+1);
        let sorted = Object.entries(counts).sort((a,b)=>b[1]-a[1]);
        top6Html += `<p>Posisi ${['Ribuan','Ratusan','Puluhan','Satuan'][idx]} - Top 6: ${sorted.slice(0,6).map(x=>x[0]+"("+x[1]+")").join(", ")}</p>`;
        top1Html += `<p>Posisi ${['Ribuan','Ratusan','Puluhan','Satuan'][idx]} - Top 1: ${sorted[0][0]} (${sorted[0][1]})</p>`;
    });
    document.getElementById('top6').innerHTML = top6Html;
    document.getElementById('top1').innerHTML = top1Html;
}

function addNewNumber(){
    let val = document.getElementById('newNumber').value.trim();
    if(val.length!==4 || isNaN(val)) { alert('Masukkan 4 digit angka!'); return; }
    numbers.push(val);
    saveData();
    analyze();
    document.getElementById('newNumber').value = '';
}

function importOldData(){
    let raw = document.getElementById('importData').value;
    if(!raw) return;
    let imported = raw.split(/[\s,]+/).map(x=>x.trim()).filter(x=>x.match(/^\d{4}$/));
    numbers = numbers.concat(imported);
    saveData();
    analyze();
    document.getElementById('importData').value = '';
}

function clearData(){
    if(confirm('Yakin ingin menghapus semua data histori?')){
        numbers = [];
        localStorage.removeItem('numbers');
        saveData();
        document.getElementById('top6').innerHTML = '';
        document.getElementById('top1').innerHTML = '';
    }
}

// Initialize
saveData();
analyze();
</script>

</body>
</html>
