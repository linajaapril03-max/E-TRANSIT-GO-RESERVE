<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>E TRANSIT GO RESERVE</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@900&display=swap');

body {
  margin: 0; padding: 0;
  font-family: Arial, sans-serif;
  background: #f5f8ff;
  color: #111;
  display: flex;
  flex-direction: column;
  align-items: center;
  min-height: 100vh;
}

/* TITLE */
.title {
  font-size: 36px;
  font-family: 'Orbitron', sans-serif;
  font-weight: 900;
  margin: 20px 0;
  color: #0074D9;
  text-align: center;
  text-shadow: 0 0 12px #0074D940;
}

/* USER DISPLAY BAR */
.user-display {
  position: relative;
  width: 92%;
  max-width: 450px;
  margin: 10px auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 12px;
  background: #fff;
  border: 2px solid #0074D9;
  border-radius: 12px;
  box-shadow: 0 0 12px #0074D940;
  font-weight: bold;
  color: #000;
}
.user-display button {
  margin-left: 10px;
  padding: 6px 10px;
  border-radius: 8px;
  border: 2px solid #0074D9;
  cursor: pointer;
  background: #0074D9;
  color: #fff;
  font-weight: bold;
  transition: 0.2s;
}
.user-display button:hover {
  background: #005fa3;
  box-shadow: 0 0 12px #0074D9;
}

/* CONTAINER & BOX */
.container { width: 92%; max-width: 450px; margin-bottom: 30px; }
.box {
  background: rgba(255,255,255,0.95);
  backdrop-filter: blur(6px);
  padding: 20px;
  border-radius: 16px;
  border: 2px solid #0074D9;
  box-shadow: 0 0 15px #0074D940;
}

/* LABEL & INPUT */
.label {
  color: #111;
  font-weight: bold;
  margin-bottom: 6px;
  font-size: 14px;
  display: flex;
  align-items: center;
  gap: 6px;
}
input, select {
  width: 100%;
  padding: 12px;
  border-radius: 10px;
  border: 2px solid #0074D9;
  background: #fff;
  color: #111;
  font-size: 15px;
  margin-bottom: 12px;
}

/* BUTTONS */
.home-buttons, .btn-group {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.feature-btn, .btn-group button {
  padding: 14px;
  font-size: 18px;
  font-weight: bold;
  border-radius: 16px;
  border: 2px solid #0074D9;
  cursor: pointer;
  background: #0074D9;
  color: #fff;
  box-shadow: 0 0 15px #0074D940;
  transition: .2s;
}
.feature-btn:hover, .btn-group button:hover {
  transform: scale(1.03);
  box-shadow: 0 0 22px #005fa3;
}

/* SEAT MAP */
.seat-map {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-top: 10px;
  justify-items: center;
}
.seat {
  width: 60px; height: 60px;
  background: #fff;
  border: 2px solid #0074D9;
  color: #111;
  border-radius: 12px;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  font-weight: bold;
  transition: 0.2s;
}
.seat:hover { background: #0074D940; color: #fff; }
.seat.selected { background: #0074D9; color: #fff; }
.seat.occupied { background: #555; color: #aaa; cursor: not-allowed; border: 2px solid #ff4d4d; }

/* PRICE & ETA BOX */
.price-box, .eta-box {
  padding: 12px;
  border-radius: 12px;
  text-align: center;
  margin-bottom: 10px;
  font-size: 16px;
  font-weight: bold;
}
.price-box { background: #e6f2ff; border: 2px solid #0074D9; color: #111; }
.eta-box { background: #f0f8ff; border: 2px solid #0074D9; color: #111; }

/* MODAL STYLES */
.modal {
  position: fixed;
  top:0; left:0;
  width:100%; height:100%;
  background: rgba(0,0,0,0.5);
  display: none;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}
.modal-content {
  background: #fff;
  padding: 20px;
  border-radius: 16px;
  max-width: 400px;
  width: 90%;
  text-align: center;
  box-shadow: 0 0 20px #0074D9;
}
.modal-content h3 {
  margin-top:0;
  color:#0074D9;
}
.modal-content img {
  width:200px;
  margin: 10px 0;
  border-radius:12px;
}
.modal-content button {
  padding: 12px 16px;
  margin-top: 10px;
  border-radius: 12px;
  border: 2px solid #0074D9;
  background: #0074D9;
  color: #fff;
  font-weight: bold;
  cursor: pointer;
  transition:0.2s;
}
.modal-content button:hover {
  background:#005fa3;
}
.final-receipt {
  background: #fff;
  border-radius: 16px;
  padding: 20px;
  max-width: 400px;
  width: 90%;
  text-align: left;
  box-shadow: 0 0 20px #0074D9;
  margin: auto;
}
</style>
</head>
<body>

<div class="title">🚌 E TRANSIT GO RESERVE 🚌</div>

<!-- USER DISPLAY -->
<div class="user-display" id="userDisplay" style="display:none;">
  <div>Logged in as <span id="loggedUser"></span></div>
  <button id="logoutBtn">Logout</button>
</div>

<!-- LOGIN / REGISTER -->
<div id="loginPage" class="container">
  <div class="box">
    <div class="label">👤 Username</div>
    <input id="loginUsername" type="text" placeholder="Enter username..." />
    <div class="label">🔒 Password</div>
    <input id="loginPassword" type="password" placeholder="Enter password..." />
    <div class="btn-group">
      <button id="loginBtn">Login</button>
      <button id="registerBtn">Register</button>
    </div>
  </div>
</div>

<!-- HOME PAGE -->
<div id="homePage" class="container" style="display:none;">
  <div class="home-buttons">
    <button class="feature-btn" id="featureReserve">💺 RESERVE SEAT</button>
    <button class="feature-btn" id="featureReservedList">📋 RESERVED SEATS (Company)</button>
  </div>
  <div id="reservedList" class="box" style="margin-top:10px;"></div>
</div>

<!-- SEAT SELECTION -->
<div id="seatPage" class="container" style="display:none;">
  <div class="box">
    <div class="label">👤 Passenger Name</div>
    <input id="passengerName" type="text" placeholder="Enter your name..." />
    <div class="label">🚌 Select Trip</div>
    <select id="tripSelect">
      <option value="">Select Trip</option>
      <option value="granada-burgos">Granada ➡ Burgos</option>
      <option value="burgos-granada">Burgos ➡ Granada</option>
    </select>
    <div class="label">📍 Drop-off Location</div>
    <select id="locationSelect"><option value="">Select Location</option></select>
    <div class="label">📌 Current Location</div>
    <input type="text" id="currentLoc" placeholder="Detecting..." readonly />
    <div class="price-box" id="priceBox">💵 Price: 0</div>
    <div class="eta-box" id="etaBox">h🕒 ETA: -</div>
    <div class="label">💺 Select Seat</div>
    <div class="seat-map" id="seatMap">
      <div class="seat">1A</div><div class="seat">1B</div><div class="seat">1C</div>
      <div class="seat">2A</div><div class="seat">2B</div><div class="seat">2C</div>
      <div class="seat">3A</div><div class="seat">3B</div><div class="seat">3C</div>
      <div class="seat">4A</div><div class="seat">4B</div><div class="seat">4C</div>
      <div class="seat">5A</div><div class="seat">5B</div><div class="seat">5C</div>
      <div class="seat">6A</div><div class="seat">6B</div><div class="seat">6C</div>
    </div>
    <div class="btn-group">
      <button id="reserveBtn">Reserve</button>
      <button id="deleteBtn">Clear</button>
      <button id="seatBack">Back</button>
    </div>
  </div>
</div>

<!-- PAYMENT & QR MODALS -->
<div id="paymentModal" class="modal">
  <div class="modal-content" id="paymentModalContent">
    <h3>💳 Choose Payment Method</h3>
    <button id="payGCashBtn">📱 GCash</button>
    <button id="payMayaBtn">📱 Maya</button>
    <button id="paymentCancelBtn">⬅ Cancel</button>
  </div>
</div>

<div id="qrModal" class="modal">
  <div class="modal-content" id="qrModalContent"></div>
</div>

<div id="receiptModal" class="modal">
  <div class="modal-content" id="receiptModalContent"></div>
</div>

<script>
// ---------------- USER SYSTEM ----------------
let users = JSON.parse(localStorage.getItem('users') || '{}');
let currentUser = localStorage.getItem('currentUser') || null;

const loginPage = document.getElementById("loginPage");
const homePage = document.getElementById("homePage");
const userDisplay = document.getElementById("userDisplay");
const loggedUser = document.getElementById("loggedUser");

function showHome(){
  loginPage.style.display="none";
  homePage.style.display="block";
  userDisplay.style.display="flex";
  loggedUser.textContent=currentUser;
}

// LOGIN
document.getElementById("loginBtn").onclick=()=>{
  const username=document.getElementById("loginUsername").value.trim();
  const password=document.getElementById("loginPassword").value.trim();
  if(!username||!password){alert("Enter username and password!");return;}
  if(users[username]&&users[username].password===password){
    currentUser=username;
    localStorage.setItem('currentUser',currentUser);
    showHome();
  }else{alert("Invalid credentials!");}
};

// REGISTER
document.getElementById("registerBtn").onclick=()=>{
  const username=document.getElementById("loginUsername").value.trim();
  const password=document.getElementById("loginPassword").value.trim();
  if(!username||!password){alert("Enter username and password!");return;}
  if(users[username]){alert("Account already exists!");return;}
  users[username]={password:password,reservations:[]};
  localStorage.setItem('users',JSON.stringify(users));
  alert("Account created! You can now login.");
};

// LOGOUT
document.getElementById("logoutBtn").onclick=()=>{
  currentUser=null;
  localStorage.removeItem('currentUser');
  homePage.style.display="none";
  userDisplay.style.display="none";
  loginPage.style.display="block";
};

if(currentUser) showHome();

// ---------------- NAVIGATION ----------------
const seatPage=document.getElementById('seatPage');
document.getElementById("featureReserve").onclick=()=>{
  homePage.style.display="none";
  seatPage.style.display="block";
};
document.getElementById("seatBack").onclick=()=>{
  seatPage.style.display="none";
  homePage.style.display="block";
};

// ---------------- CURRENT LOCATION ----------------
const currentLoc=document.getElementById("currentLoc");
if(navigator.geolocation){
  navigator.geolocation.getCurrentPosition(pos=>{
    currentLoc.value=`Lat: ${pos.coords.latitude.toFixed(5)}, Lon: ${pos.coords.longitude.toFixed(5)}`;
  },err=>{currentLoc.value="Unable to detect location";});
}

// ---------------- DROP-OFF LOCATIONS ----------------
const locationSelect=document.getElementById("locationSelect");
const tripsLocations={
  "granada-burgos":["Emiliano","Rosario","San Dionisio","Abada","Providence","San Miguel","Pinetree","Maranatha","Solidad","Palmheaven","Villeta","Fortune Towne","Kamingawan","Helvetia","Robinson","Lopues","Villamonte","Bangga Patyo","STI","Burgos"],
  "burgos-granada":["Burgos","STI","Bangga Patyo","Villamonte","Lopues","Robinson","Helvetia","Kamingawan","Fortune Towne","Villeta","Palmheaven","Solidad","Maranatha","Pinetree","San Miguel","Providence","Abada","San Dionisio","Rosario","Emiliano","Granada"]
};
document.getElementById("tripSelect").onchange=()=>{
  locationSelect.innerHTML=`<option value="">Select Location</option>`;
  const trip=document.getElementById("tripSelect").value;
  if(trip&&tripsLocations[trip]){
    tripsLocations[trip].forEach(loc=>{
      const opt=document.createElement("option");
      opt.value=loc; opt.textContent=loc;
      locationSelect.appendChild(opt);
    });
  }
};

// ---------------- SEAT SELECTION ----------------
let selectedSeat=null;
let occupiedSeats=JSON.parse(localStorage.getItem('occupiedSeats')||'{}');
function getOccupiedSeats(trip){ if(!occupiedSeats[trip]) occupiedSeats[trip]=[]; return occupiedSeats[trip]; }
function refreshSeats(){
  const trip=document.getElementById("tripSelect").value;
  if(!trip) return;
  const tripSeats=getOccupiedSeats(trip);
  document.querySelectorAll(".seat").forEach(seat=>{
    if(tripSeats.includes(seat.textContent)){
      seat.classList.add("occupied");
      seat.classList.remove("selected");
    }else{
      seat.classList.remove("occupied","selected");
    }
  });
}
refreshSeats();
document.querySelectorAll(".seat").forEach(seat=>{
  seat.onclick=()=>{
    const trip=document.getElementById("tripSelect").value;
    if(!trip){alert("Select a trip first!");return;}
    const tripSeats=getOccupiedSeats(trip);
    if(tripSeats.includes(seat.textContent)){alert("Seat is not available!"); return;}
    document.querySelectorAll(".seat").forEach(s=>s.classList.remove("selected"));
    seat.classList.add("selected");
    selectedSeat=seat.textContent;
  };
});

// ---------------- PRICE & ETA ----------------
const priceBox=document.getElementById("priceBox");
const etaBox=document.getElementById("etaBox");
document.getElementById("locationSelect").onchange=()=>{
  const locIndex=document.getElementById("locationSelect").selectedIndex;
  if(locIndex>0){
    let price=15+locIndex*0.5;
    if(price>20) price=20;
    priceBox.textContent="💵 Price: "+price.toFixed(2);
    let eta=45+locIndex;
    etaBox.textContent="🕒 ETA: "+eta+" min";
  }else{ priceBox.textContent="💵 Price: 0"; etaBox.textContent="🕒 ETA: -"; }
};

// ---------------- RESERVE & PAYMENT ----------------
document.getElementById("reserveBtn").onclick=()=>{
  const name=document.getElementById("passengerName").value.trim();
  const trip=document.getElementById("tripSelect").value;
  const loc=document.getElementById("locationSelect").value;
  const curLoc=document.getElementById("currentLoc").value;
  if(!name||!trip||!loc||!selectedSeat){alert("Complete all fields!");return;}
  const tripSeats=getOccupiedSeats(trip);
  tripSeats.push(selectedSeat);
  occupiedSeats[trip]=tripSeats;
  localStorage.setItem('occupiedSeats',JSON.stringify(occupiedSeats));
  refreshSeats();

  const busName="GANADA Bus #2";
  users[currentUser].reservations.push({passenger:name,trip:trip,location:loc,seat:selectedSeat,price:priceBox.textContent,eta:etaBox.textContent,bus:busName,currentLoc:curLoc});
  localStorage.setItem('users',JSON.stringify(users));

  // Show payment modal
  document.getElementById("paymentModal").style.display="flex";
};

// Payment modal buttons
  // ---------------- PAYMENT MODAL ----------------
const paymentModal = document.getElementById("paymentModal");
const qrModal = document.getElementById("qrModal");
const qrModalContent = document.getElementById("qrModalContent");
const receiptModal = document.getElementById("receiptModal");
const receiptModalContent = document.getElementById("receiptModalContent");

document.getElementById("paymentCancelBtn").onclick = () => {
  paymentModal.style.display = "none";
};

// GCash Button
document.getElementById("payGCashBtn").onclick = () => {
  paymentModal.style.display = "none";
  qrModalContent.innerHTML = `
    <h3>📱 GCash Payment</h3>
    <img src="https://scontent.fceb5-1.fna.fbcdn.net/v/t39.30808-6/352434567_123456789_n.jpg" alt="GCash QR">
    <p>GCash Number: 09171234567</p>
    <button id="payGCashConfirm">Pay</button>
    <button id="qrCancel">Cancel</button>
  `;
  qrModal.style.display = "flex";

  document.getElementById("qrCancel").onclick = () => qrModal.style.display = "none";
  document.getElementById("payGCashConfirm").onclick = () => finalizePayment("GCash");
};

// Maya Button
document.getElementById("payMayaBtn").onclick = () => {
  paymentModal.style.display = "none";
  qrModalContent.innerHTML = `
    <h3>📱 Maya Payment</h3>
    <img src="https://scontent.fceb5-1.fna.fbcdn.net/v/t39.30808-6/352434567_987654321_n.jpg" alt="Maya QR">
    <p>Maya Number: 09187654321</p>
    <button id="payMayaConfirm">Pay</button>
    <button id="qrCancel">Cancel</button>
  `;
  qrModal.style.display = "flex";

  document.getElementById("qrCancel").onclick = () => qrModal.style.display = "none";
  document.getElementById("payMayaConfirm").onclick = () => finalizePayment("Maya");
};

// ---------------- FINALIZE PAYMENT ----------------
function finalizePayment(method) {
  qrModal.style.display = "none";

  const reservation = users[currentUser].reservations.slice(-1)[0];
  const date = new Date();

  receiptModalContent.innerHTML = `
    <h3>🧾 RECEIPT</h3>
    👤 Passenger: ${reservation.passenger}<br>
    🚌 Trip: ${reservation.trip.replace("-", " ➡ ")}<br>
    📍 Drop-off: ${reservation.location}<br>
    💺 Seat: ${reservation.seat}<br>
    💵 Price: ${reservation.price.replace("💵 Price: ","")}<br>
    🕒 ETA: ${reservation.eta.replace("🕒 ETA: ","")}<br>
    🚌 Bus: ${reservation.bus}<br>
    📍 Current Location: ${reservation.currentLoc}<br>
    💳 Payment: ${method}<br>
    📅 Date: ${date.toLocaleDateString()} ${date.toLocaleTimeString()}<br>
    <button id="receiptBackBtn">Back to Home</button>
  `;
  receiptModal.style.display = "flex";

  document.getElementById("receiptBackBtn").onclick = () => {
    receiptModal.style.display = "none";
    showHome();
  };
}

// ---------------- RESERVED SEATS LIST ----------------
document.getElementById("featureReservedList").onclick = () => {
  const listDiv = document.getElementById("reservedList");
  listDiv.innerHTML = "";
  Object.keys(users).forEach(u => {
    users[u].reservations.forEach(r => {
      const div = document.createElement("div");
      div.style.borderBottom = "1px dashed #0074D9";
      div.style.padding = "6px 0";
      div.innerHTML = `👤 <b>${r.passenger}</b> | 🚌 ${r.trip.replace("-", " ➡ ")} | 📍 ${r.location} | 💺 ${r.seat} | 🚌 ${r.bus} | ${r.price} | ${r.eta}`;
      listDiv.appendChild(div);
    });
  });
  alert("Reserved seats list updated!");
};

// ---------------- CLEAR FORM ----------------
document.getElementById("deleteBtn").onclick = () => {
  document.getElementById("passengerName").value = "";
  document.getElementById("tripSelect").value = "";
  document.getElementById("locationSelect").innerHTML = `<option value="">Select Location</option>`;
  selectedSeat = null;
  refreshSeats();
};
</script>
</body>
</html>
