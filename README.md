<!doctype html>

<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Toko Keren — Demo Toko Online</title>
  <meta name="description" content="Template toko online responsif — grid produk, keranjang, dan UI modern." />
  <style>
    /* --- Reset & variables --- */
    :root{
      --bg:#0f1724; /* deep background */
      --card:#0b1220;
      --muted:#94a3b8;
      --accent:#7c3aed; /* violet */
      --accent-2:#06b6d4; /* cyan */
      --glass: rgba(255,255,255,0.04);
      --radius:14px;
      --shadow: 0 10px 30px rgba(2,6,23,0.6);
      --max-width:1200px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;background:linear-gradient(180deg,#081024 0%, #071426 100%);color:#e6eef8;font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, 'Helvetica Neue', Arial; -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale; padding:32px;display:flex;justify-content:center;
    }
    .wrap{width:100%;max-width:var(--max-width);}/* --- Header --- */
header{display:flex;align-items:center;justify-content:space-between;gap:18px;margin-bottom:28px}
.brand{display:flex;align-items:center;gap:12px}
.logo{width:48px;height:48px;border-radius:12px;background:linear-gradient(135deg,var(--accent),var(--accent-2));display:flex;align-items:center;justify-content:center;font-weight:700;color:white}
nav{display:flex;gap:14px;align-items:center}
nav a{color:var(--muted);text-decoration:none;font-weight:600}
.search{flex:1;max-width:560px;margin:0 18px}
.search input{width:100%;padding:12px 14px;border-radius:12px;border:0;background:var(--card);color:inherit;outline:none;box-shadow:inset 0 1px 0 rgba(255,255,255,0.02)}

.actions{display:flex;align-items:center;gap:12px}
.icon-btn{background:var(--card);border-radius:12px;padding:10px 12px;border:0;color:var(--muted);cursor:pointer}
.cart-badge{background:var(--accent);color:white;padding:4px 8px;border-radius:999px;font-size:13px;margin-left:6px}

/* --- Hero / Filters --- */
.hero{display:flex;align-items:center;justify-content:space-between;gap:20px;margin-bottom:22px}
.hero-left{max-width:620px}
.hero h1{margin:0;font-size:28px}
.hero p{margin:6px 0 0;color:var(--muted)}
.filters{display:flex;gap:10px;align-items:center}
.chip{background:var(--card);padding:8px 12px;border-radius:999px;font-weight:600;color:var(--muted);cursor:pointer;border:1px solid rgba(255,255,255,0.02)}

/* --- Grid --- */
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:18px}
.product{background:linear-gradient(180deg, rgba(255,255,255,0.02), transparent);padding:14px;border-radius:12px;border:1px solid rgba(255,255,255,0.02);display:flex;flex-direction:column;gap:10px}
.media{height:160px;border-radius:10px;background:linear-gradient(135deg,#0b1220, #071025);display:flex;align-items:center;justify-content:center;color:var(--muted);font-weight:600}
.title{font-weight:700}
.price{margin-top:auto;font-weight:800}
.btn-add{margin-top:8px;padding:10px;border-radius:10px;border:0;cursor:pointer;background:linear-gradient(90deg,var(--accent),var(--accent-2));color:white;font-weight:700}

/* --- Cart sidebar --- */
.cart-panel{position:fixed;right:28px;top:28px;width:340px;max-height:calc(100vh - 56px);background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));backdrop-filter: blur(8px);box-shadow:var(--shadow);border-radius:16px;padding:16px;display:flex;flex-direction:column;gap:12px;transform:translateX(120%);transition:transform .28s cubic-bezier(.2,.9,.3,1);z-index:60}
.cart-panel.open{transform:translateX(0)}
.cart-item{display:flex;gap:12px;align-items:center}
.cart-item .thumb{width:56px;height:56px;border-radius:8px;background:var(--glass);display:flex;align-items:center;justify-content:center;color:var(--muted)}
.cart-footer{margin-top:auto}
.checkout{width:100%;padding:12px;border-radius:10px;border:0;background:linear-gradient(90deg,var(--accent),var(--accent-2));font-weight:800;color:white}

/* --- Empty / No results --- */
.empty{padding:40px;border-radius:12px;text-align:center;color:var(--muted)}

/* --- Responsiveness --- */
@media (max-width:1100px){.grid{grid-template-columns:repeat(3,1fr)}}
@media (max-width:820px){
  header{flex-direction:column;align-items:stretch}
  .search{order:3;margin:12px 0}
  .grid{grid-template-columns:repeat(2,1fr)}
  .hero{flex-direction:column;align-items:flex-start}
  .cart-panel{right:16px;left:auto;width:90%;}
}
@media (max-width:520px){
  .grid{grid-template-columns:1fr}
  .brand .logo{width:40px;height:40px}
}

/* small helpers */
.muted{color:var(--muted)}
.price small{font-weight:600;color:var(--muted);font-size:13px}

  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo">TK</div>
        <div>
          <div style="font-weight:800">Toko Keren</div>
          <div class="muted" style="font-size:13px">Barang kece, harga ramah</div>
        </div>
      </div><div class="search">
    <input id="searchInput" placeholder="Cari produk... (mis. sepatu, jaket, tas)" aria-label="Cari produk">
  </div>

  <div class="actions">
    <nav aria-label="Main navigation">
      <a href="#">Kategori</a>
      <a href="#">Promo</a>
      <a href="#">Bantuan</a>
    </nav>
    <button class="icon-btn" id="favBtn" title="Favorit">❤</button>
    <button class="icon-btn" id="cartBtn" aria-haspopup="dialog" aria-expanded="false" title="Keranjang">🛒 <span class="cart-badge" id="cartCount">0</span></button>
  </div>
</header>

<section class="hero">
  <div class="hero-left">
    <h1>Belanja barang keren. Cepat — Aman — Bergaya.</h1>
    <p class="muted">Pilih dari koleksi terbaru kami. Klik produk untuk melihat detail atau tambahkan langsung ke keranjang.</p>
  </div>
  <div class="filters">
    <div class="chip" data-filter="all">Semua</div>
    <div class="chip" data-filter="new">Baru</div>
    <div class="chip" data-filter="best">Terlaris</div>
    <div class="chip" data-filter="sale">Sale</div>
  </div>
</section>

<main>
  <div id="productGrid" class="grid" aria-live="polite"></div>
  <div id="noResults" class="empty" style="display:none">Tidak ada produk yang cocok.</div>
</main>

  </div>  <!-- Cart panel -->  <aside id="cartPanel" class="cart-panel" role="dialog" aria-label="Keranjang belanja">
    <h3 style="margin:0">Keranjang Anda</h3>
    <div id="cartList" style="display:flex;flex-direction:column;gap:10px;overflow:auto;max-height:360px;padding-right:6px"></div>
    <div class="cart-footer">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px"><div class="muted">Subtotal</div><div id="subtotal">Rp0</div></div>
      <button id="checkoutBtn" class="checkout">Checkout</button>
    </div>
  </aside>  <script>
    // Demo data — dalam praktik, ambil dari API
    const products = [
      {id:1,name:'Sneakers Aero',price:450000,tag:'best'},
      {id:2,name:'Jaket Parka',price:620000,tag:'new'},
      {id:3,name:'Tas Selempang',price:180000,tag:'sale'},
      {id:4,name:'Kacamata Retro',price:125000,tag:'best'},
      {id:5,name:'Headphone Pro',price:820000,tag:'new'},
      {id:6,name:'Kaos Vintage',price:95000,tag:'sale'},
      {id:7,name:'Celana Chino',price:210000,tag:'best'},
      {id:8,name:'Jam Tangan Slim',price:350000,tag:'new'}
    ];

    const grid = document.getElementById('productGrid');
    const searchInput = document.getElementById('searchInput');
    const cartBtn = document.getElementById('cartBtn');
    const cartPanel = document.getElementById('cartPanel');
    const cartList = document.getElementById('cartList');
    const cartCount = document.getElementById('cartCount');
    const subtotalEl = document.getElementById('subtotal');

    let cart = {};

    function formatIDR(v){return 'Rp' + v.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.');}

    function renderProducts(items){
      grid.innerHTML = '';
      if(items.length === 0){document.getElementById('noResults').style.display='block';return}
      document.getElementById('noResults').style.display='none';
      items.forEach(p => {
        const el = document.createElement('article');el.className='product';
        el.innerHTML = `
          <div class="media">${p.name}</div>
          <div style="display:flex;flex-direction:column;gap:6px">
            <div class="title">${p.name}</div>
            <div class="muted">Tag: ${p.tag}</div>
            <div class="price">${formatIDR(p.price)} <small>/ pcs</small></div>
            <button class="btn-add" data-id="${p.id}">Tambah ke keranjang</button>
          </div>
        `;
        grid.appendChild(el);
      });
    }

    function addToCart(id){
      const p = products.find(x=>x.id===id);
      if(!p) return;
      if(cart[id]) cart[id].qty += 1; else cart[id] = {product:p, qty:1};
      updateCartUI();
    }

    function updateCartUI(){
      cartList.innerHTML = '';
      const keys = Object.keys(cart);
      if(keys.length === 0){ cartList.innerHTML = '<div class="muted">Keranjang kosong</div>'; subtotalEl.textContent='Rp0'; cartCount.textContent='0'; return }
      let subtotal = 0; let totalQty = 0;
      keys.forEach(k=>{
        const item = cart[k];
        subtotal += item.product.price * item.qty; totalQty += item.qty;
        const row = document.createElement('div'); row.className='cart-item';
        row.innerHTML = `
          <div class="thumb">${item.product.name.split(' ')[0]}</div>
          <div style="flex:1">
            <div style="font-weight:700">${item.product.name}</div>
            <div class="muted">${formatIDR(item.product.price)} x ${item.qty}</div>
          </div>
          <div style="display:flex;flex-direction:column;gap:6px;align-items:flex-end">
            <button data-action="inc" data-id="${k}" style="border:0;background:transparent;color:var(--accent);cursor:pointer">＋</button>
            <button data-action="dec" data-id="${k}" style="border:0;background:transparent;color:var(--muted);cursor:pointer">－</button>
          </div>
        `;
        cartList.appendChild(row);
      });
      subtotalEl.textContent = formatIDR(subtotal);
      cartCount.textContent = String(totalQty);
    }

    // initial render
    renderProducts(products);
    updateCartUI();

    // events
    document.body.addEventListener('click', (e)=>{
      if(e.target.matches('.btn-add')){
        const id = Number(e.target.getAttribute('data-id')); addToCart(id);
        // small visual feedback
        e.target.textContent = '✓ Ditambahkan'; setTimeout(()=>e.target.textContent='Tambah ke keranjang',800);
      }
      if(e.target.closest('#cartBtn')){
        const open = cartPanel.classList.toggle('open');
        cartBtn.setAttribute('aria-expanded', String(open));
      }
      if(e.target.getAttribute('data-action')){
        const a = e.target.getAttribute('data-action'); const id = e.target.getAttribute('data-id');
        if(a==='inc') cart[id].qty +=1;
        if(a==='dec') { cart[id].qty -=1; if(cart[id].qty<=0) delete cart[id]; }
        updateCartUI();
      }
    });

    // search & filters
    searchInput.addEventListener('input', (e)=>{
      const q = e.target.value.trim().toLowerCase();
      const filtered = products.filter(p=>p.name.toLowerCase().includes(q) || p.tag.toLowerCase().includes(q));
      renderProducts(filtered);
    });

    document.querySelectorAll('.chip').forEach(c=>c.addEventListener('click', ()=>{
      const f = c.getAttribute('data-filter');
      if(f==='all') renderProducts(products);
      else renderProducts(products.filter(p=>p.tag===f));
    }));

    // checkout (demo)
    document.getElementById('checkoutBtn').addEventListener('click', ()=>{
      if(Object.keys(cart).length===0){ alert('Keranjang kosong'); return }
      alert('Demo checkout. Implementasikan alur pembayaran di backend.');
    });

  </script></body>
</html>
