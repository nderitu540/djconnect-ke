<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DJConnect KE | Kenya’s DJ & MC Booking Platform</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; background: #f6f6f6; color: #222; }
    header { background: #0f172a; color: #fff; padding: 24px; text-align: center; }
    nav a { color: #fff; margin: 0 10px; text-decoration: none; font-weight: bold; }
    section { padding: 50px 20px; max-width: 1100px; margin: auto; }
    h2 { margin-bottom: 20px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 20px; }
    .card { background: #fff; padding: 22px; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.08); }
    .btn { background: #f97316; color: #fff; border: none; padding: 12px 18px; border-radius: 6px; cursor: pointer; }
    .btn.dark { background: #0f172a; }
    input, select { width: 100%; padding: 10px; margin-top: 8px; margin-bottom: 12px; }
    footer { background: #0f172a; color: #fff; text-align: center; padding: 25px; }
    .tag { background: #e2e8f0; padding: 4px 10px; border-radius: 20px; display: inline-block; font-size: 12px; }
  </style>
</head>
<body>

<header>
  <h1>DJConnect KE</h1>
  <p>Book verified DJs & MCs. Secure payments. Fair pricing.</p>
  <nav>
    <a href="#book">Book Talent</a>
    <a href="#join">For DJs & MCs</a>
    <a href="#pricing">Pricing</a>
    <a href="#admin">Admin</a>
  </nav>
</header>

<section>
  <h2>Why DJConnect KE Exists</h2>
  <div class="grid">
    <div class="card"><h3>Verified Professionals</h3><p>Only vetted DJs & MCs appear on the platform.</p></div>
    <div class="card"><h3>Guaranteed Payment</h3><p>Client funds held securely until the event ends.</p></div>
    <div class="card"><h3>Fair Market Pricing</h3><p>Suggested pricing bands stop undercutting.</p></div>
  </div>
</section>

<section id="book">
  <h2>Book a DJ or MC</h2>
  <div class="card">
    <form>
      <label>Event Type</label>
      <select><option>Wedding</option><option>Club</option><option>Corporate</option><option>Birthday</option></select>
      <label>City</label><input placeholder="Nairobi" />
      <label>Budget (KSh)</label><input type="number" placeholder="30000" />
      <label>Date</label><input type="date" />
      <button class="btn" type="submit">Search Talent</button>
    </form>
  </div>
</section>

<section>
  <h2>Available DJs & MCs (Demo)</h2>
  <div class="grid">
    <div class="card"><h3>DJ Alpha</h3><span class="tag">Wedding • Nairobi</span><p>⭐ 4.8 | 120 gigs</p><button class="btn">Request Booking</button></div>
    <div class="card"><h3>MC Blaze</h3><span class="tag">Corporate • Mombasa</span><p>⭐ 4.6 | 80 gigs</p><button class="btn">Request Booking</button></div>
    <div class="card"><h3>DJ Vibe</h3><span class="tag">Club • Nairobi</span><p>⭐ 4.9 | 200 gigs</p><button class="btn">Request Booking</button></div>
  </div>
</section>

<section id="join">
  <h2>For DJs & MCs</h2>
  <div class="grid">
    <div class="card"><h3>Create Profile</h3><p>Upload ID, set category, pricing & availability.</p></div>
    <div class="card"><h3>Get Booked</h3><p>Receive booking requests & accept gigs.</p></div>
    <div class="card"><h3>Get Paid</h3><p>Automatic M-Pesa payout after event.</p></div>
  </div>
  <br />
  <button class="btn dark">Join as DJ / MC</button>
</section>

<section id="pricing">
  <h2>Platform Pricing</h2>
  <div class="grid">
    <div class="card"><h3>Per Booking</h3><p>10–15% commission</p></div>
    <div class="card"><h3>Premium DJs</h3><p>KSh 2,000 / month</p></div>
    <div class="card"><h3>Client Fee</h3><p>3% booking protection fee</p></div>
  </div>
</section>

<section id="admin">
  <h2>Admin Dashboard (Concept)</h2>
  <div class="grid">
    <div class="card"><h3>Verify Talent</h3><p>Approve or reject DJ/MC profiles</p></div>
    <div class="card"><h3>Resolve Disputes</h3><p>Handle cancellations & complaints</p></div>
    <div class="card"><h3>Analytics</h3><p>Track bookings & revenue</p></div>
  </div>
</section>

<footer>
  <p>© 2026 DJConnect KE • Built for Kenyan Creatives</p>
</footer>

</body>
</html>
