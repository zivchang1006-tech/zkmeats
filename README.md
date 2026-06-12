<img width="200" height="150" alt="beef-cuts" src="https://github.com/user-attachments/assets/60bfb0f2-09f0-4ea9-952c-1eacf85c0d0b" />
<img width="150" height="150" alt="favicon" src="https://github.com/user-attachments/assets/711284df-7d49-4f39-85ed-2eddac5f0e62" /><img width="200" height="150" alt="seafood" src="https://github.com/user-attachments/assets/94b1cd6c-d2a7-4dc8-8e64-11bc7d00791b" />
<img width="200" height="150" alt="ranch-equipment" src="https://github.com/user-attachments/assets/a996c8ac-8eaf-40a4-a642-b1ab350d3f01" />
<img width="200" height="150" alt="pork" src="https://github.com/user-attachments/assets/2b004596-0737-48af-8cac-e21091b6f457" />
<img width="200" height="150" alt="og-cover" src="https://github.com/user-attachments/assets/26aa1d2b-0001-4e08-a5d2-b75f35e550bb" />
[index.html](https://github.com/user-attachments/files/28871902/index.html)
<!doctype html>
<html lang="zh-Hant" class="scroll-smooth">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Zeal Kingdom｜肉領域｜Built on Passion for Quality</title>
  <meta name="description" content="Zeal Kingdom｜肉領域，專注澳洲、美國、紐西蘭牛肉，以及豬肉、海鮮等優質肉品代理買賣。以專業、精準、可信的國際供應鏈，為客戶挑選最好的肉品。" />
  <meta name="keywords" content="Zeal Kingdom, 肉領域, 牛肉代理, 澳洲牛肉, 美國牛肉, 紐西蘭牛肉, 豬肉, 海鮮, B2B肉品供應, Meat Sourcing Taiwan" />
  <meta property="og:title" content="Zeal Kingdom｜肉領域" />
  <meta property="og:description" content="源於熱情，成於品質。為客戶挑選出最好的肉品。" />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="assets/og-cover.svg" />
  <link rel="icon" href="assets/favicon.svg" type="image/svg+xml" />
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: { ink:'#080808', charcoal:'#151515', ivory:'#F8F3E8', gold:'#C7A15A', hay:'#E7D7B0' },
          fontFamily: { sans:['Inter','Noto Sans TC','ui-sans-serif','system-ui'], serif:['Georgia','serif'] },
          boxShadow: { soft:'0 20px 70px rgba(0,0,0,.14)' }
        }
      }
    }
  </script>
  <style>
    .hero-bg{background:radial-gradient(circle at 20% 10%,rgba(199,161,90,.28),transparent 34%),linear-gradient(135deg,#080808 0%,#17120a 50%,#050505 100%)}
    .glass{background:rgba(255,255,255,.09);backdrop-filter:blur(18px);border:1px solid rgba(255,255,255,.16)}
    .reveal{opacity:0;transform:translateY(18px);transition:.7s ease}.reveal.show{opacity:1;transform:none}
    .grain:before{content:"";position:absolute;inset:0;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.16'/%3E%3C/svg%3E");opacity:.25;pointer-events:none}
  </style>
</head>
<body class="bg-ivory text-ink antialiased">
  <header class="fixed top-0 inset-x-0 z-50 bg-ivory/85 backdrop-blur border-b border-black/5">
    <nav class="max-w-7xl mx-auto px-5 py-4 flex items-center justify-between">
      <a href="#home" class="flex items-center gap-3 font-semibold tracking-wide"><span class="grid place-items-center w-10 h-10 rounded-full bg-ink text-gold font-serif">ZK</span><span>Zeal Kingdom｜肉領域</span></a>
      <button id="menuBtn" class="md:hidden text-2xl">☰</button>
      <div id="menu" class="hidden md:flex items-center gap-7 text-sm font-medium">
        <a href="#about" class="hover:text-gold">About</a><a href="#brands" class="hover:text-gold">Brands</a><a href="#products" class="hover:text-gold">Products</a><a href="#applications" class="hover:text-gold">Applications</a><a href="#news" class="hover:text-gold">News</a><a href="#contact" class="px-5 py-2.5 rounded-full bg-ink text-white hover:bg-gold hover:text-ink">立即詢價</a>
      </div>
    </nav>
    <div id="mobileMenu" class="hidden md:hidden px-5 pb-5 grid gap-3 text-sm bg-ivory"><a href="#about">About</a><a href="#brands">Brands</a><a href="#products">Products</a><a href="#applications">Applications</a><a href="#news">News</a><a href="#contact">Contact</a></div>
  </header>

  <main id="home">
    <section class="hero-bg grain relative min-h-screen pt-28 flex items-center overflow-hidden text-white">
      <div class="max-w-7xl mx-auto px-5 grid lg:grid-cols-2 gap-12 items-center relative z-10">
        <div class="reveal">
          <p class="uppercase tracking-[.35em] text-gold text-xs mb-5">Premium Meat Selection & Sourcing</p>
          <h1 class="text-5xl md:text-7xl font-serif leading-tight">Zeal Kingdom<br><span class="text-gold">肉領域</span></h1>
          <h2 class="mt-6 text-2xl md:text-4xl font-semibold">Built on Passion for Quality.</h2>
          <p class="mt-5 text-lg text-white/78 max-w-xl">源於熱情，成於品質。專注澳洲、美國、紐西蘭牛肉，以及豬肉與海鮮代理買賣，為客戶挑選出最好的肉品。</p>
          <div class="mt-9 flex flex-wrap gap-4"><a href="#contact" class="px-7 py-4 rounded-full bg-gold text-ink font-bold hover:scale-105 transition">立即詢價</a><a href="tel:+886-000-000-000" class="px-7 py-4 rounded-full glass hover:bg-white/15 transition">電話聯繫</a><a href="mailto:hello@zealkingdom.com" class="px-7 py-4 rounded-full glass hover:bg-white/15 transition">Email</a></div>
        </div>
        <div class="reveal glass rounded-[2rem] p-5 shadow-soft">
          <div class="aspect-[4/5] rounded-[1.5rem] bg-[linear-gradient(135deg,rgba(255,255,255,.18),rgba(199,161,90,.14)),url('assets/ranch-equipment.svg')] bg-cover bg-center relative overflow-hidden">
            <div class="absolute bottom-5 left-5 right-5 glass rounded-2xl p-5"><p class="text-xs tracking-[.25em] text-gold">GLOBAL SOURCING</p><p class="mt-2 text-2xl font-serif">Australia · USA · New Zealand</p></div>
          </div>
        </div>
      </div>
    </section>

    <section id="about" class="py-24 px-5"><div class="max-w-7xl mx-auto grid lg:grid-cols-3 gap-8 items-stretch">
      <div class="lg:col-span-1 reveal"><p class="text-gold font-semibold tracking-widest">ABOUT US</p><h2 class="mt-4 text-4xl md:text-5xl font-serif">專業肉品代理買賣夥伴</h2></div>
      <div class="lg:col-span-2 grid md:grid-cols-3 gap-5">
        <article class="reveal bg-white rounded-3xl p-7 shadow-soft"><h3 class="text-xl font-bold">精準挑選</h3><p class="mt-3 text-black/65">依據客戶通路、菜單、成本與規格需求，媒合合適產地與部位。</p></article>
        <article class="reveal bg-white rounded-3xl p-7 shadow-soft"><h3 class="text-xl font-bold">國際供應</h3><p class="mt-3 text-black/65">代理澳洲、美國、紐西蘭牛肉，並延伸豬肉、海鮮等品項。</p></article>
        <article class="reveal bg-white rounded-3xl p-7 shadow-soft"><h3 class="text-xl font-bold">可信服務</h3><p class="mt-3 text-black/65">重視品質、文件、交期與穩定供應，讓採購決策更有效率。</p></article>
      </div></div></section>

    <section id="brands" class="py-20 bg-charcoal text-white px-5"><div class="max-w-7xl mx-auto">
      <div class="reveal flex flex-col md:flex-row md:items-end justify-between gap-5"><div><p class="text-gold tracking-widest font-semibold">BRANDS</p><h2 class="mt-4 text-4xl font-serif">代理品牌與產地網絡</h2></div><p class="text-white/60 max-w-xl">以國際肉品市場經驗，連結穩定可靠的產地與供應鏈。</p></div>
      <div class="mt-10 grid sm:grid-cols-2 lg:grid-cols-4 gap-5">
        <div class="reveal glass rounded-3xl p-7"><p class="text-3xl">🇦🇺</p><h3 class="mt-5 text-xl font-bold">Australia Beef</h3><p class="mt-2 text-white/60">草飼、穀飼、和牛、多元規格。</p></div>
        <div class="reveal glass rounded-3xl p-7"><p class="text-3xl">🇺🇸</p><h3 class="mt-5 text-xl font-bold">USA Beef</h3><p class="mt-2 text-white/60">穩定規格與高接受度品項。</p></div>
        <div class="reveal glass rounded-3xl p-7"><p class="text-3xl">🇳🇿</p><h3 class="mt-5 text-xl font-bold">New Zealand</h3><p class="mt-2 text-white/60">天然產地形象與彈性供應。</p></div>
        <div class="reveal glass rounded-3xl p-7"><p class="text-3xl">🌊</p><h3 class="mt-5 text-xl font-bold">Pork & Seafood</h3><p class="mt-2 text-white/60">延伸餐飲與批發需求。</p></div>
      </div></div></section>

    <section id="products" class="py-24 px-5"><div class="max-w-7xl mx-auto">
      <div class="reveal text-center max-w-3xl mx-auto"><p class="text-gold tracking-widest font-semibold">PRODUCTS</p><h2 class="mt-4 text-4xl font-serif">肉品種類</h2><p class="mt-4 text-black/60">從牛肋排、牛肋條、牛腱到各式牛肉部位，協助 B2B 客戶快速找到合適規格。</p></div>
      <div class="mt-12 grid md:grid-cols-3 gap-6">
        <article class="reveal group rounded-[2rem] bg-white p-4 shadow-soft hover:-translate-y-2 transition"><div class="h-56 rounded-[1.5rem] bg-[url('assets/beef-cuts.svg')] bg-cover bg-center"></div><div class="p-5"><h3 class="text-2xl font-serif">Beef Cuts</h3><p class="mt-2 text-black/60">Ribeye, Short Rib, Shank, Striploin, Tenderloin...</p></div></article>
        <article class="reveal group rounded-[2rem] bg-white p-4 shadow-soft hover:-translate-y-2 transition"><div class="h-56 rounded-[1.5rem] bg-[url('assets/pork.svg')] bg-cover bg-center"></div><div class="p-5"><h3 class="text-2xl font-serif">Pork</h3><p class="mt-2 text-black/60">進口豬肉品項，適合加工、餐飲與批發通路。</p></div></article>
        <article class="reveal group rounded-[2rem] bg-white p-4 shadow-soft hover:-translate-y-2 transition"><div class="h-56 rounded-[1.5rem] bg-[url('assets/seafood.svg')] bg-cover bg-center"></div><div class="p-5"><h3 class="text-2xl font-serif">Seafood</h3><p class="mt-2 text-black/60">搭配肉品採購需求，提供更多餐飲供應選擇。</p></div></article>
      </div></div></section>

    <section id="applications" class="py-20 px-5 bg-white"><div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-10 items-center">
      <div class="reveal"><p class="text-gold tracking-widest font-semibold">APPLICATIONS</p><h2 class="mt-4 text-4xl font-serif">應用領域</h2><p class="mt-5 text-black/65">為餐飲品牌、牛排館、火鍋、燒肉、食品加工、量販與批發通路提供選品建議與供應媒合。</p></div>
      <div class="grid sm:grid-cols-2 gap-4"><div class="reveal rounded-3xl p-6 bg-ivory">Restaurant & Hotel</div><div class="reveal rounded-3xl p-6 bg-ivory">Wholesale</div><div class="reveal rounded-3xl p-6 bg-ivory">Food Service</div><div class="reveal rounded-3xl p-6 bg-ivory">Retail & Processing</div></div>
    </div></section>

    <section id="quote" class="py-24 px-5"><div class="max-w-5xl mx-auto bg-ink text-white rounded-[2rem] p-6 md:p-10 shadow-soft reveal">
      <p class="text-gold tracking-widest font-semibold">QUICK QUOTE</p><h2 class="mt-3 text-3xl font-serif">快速估價清單</h2><p class="mt-2 text-white/60">可先用此區初步整理需求，數量與金額會即時加總。</p>
      <div class="mt-8 overflow-x-auto"><table class="w-full text-left min-w-[680px]"><thead class="text-white/55"><tr><th class="py-3">品項</th><th>單價 / kg</th><th>數量 kg</th><th>小計</th></tr></thead><tbody id="quoteBody"></tbody></table></div>
      <div class="mt-6 flex justify-between items-center border-t border-white/10 pt-6"><button id="addRow" class="px-5 py-3 rounded-full bg-white/10 hover:bg-white/20">新增品項</button><div class="text-right"><p class="text-white/55 text-sm">Estimated Total</p><p id="total" class="text-3xl font-bold text-gold">$0</p></div></div>
    </div></section>

    <section id="news" class="py-20 px-5 bg-charcoal text-white"><div class="max-w-7xl mx-auto"><p class="text-gold tracking-widest font-semibold reveal">NEWS</p><h2 class="mt-4 text-4xl font-serif reveal">最新消息</h2><div class="mt-10 grid md:grid-cols-3 gap-5"><article class="reveal glass rounded-3xl p-7"><p class="text-gold text-sm">Market Insight</p><h3 class="mt-3 text-xl font-bold">全球肉品市場觀察</h3></article><article class="reveal glass rounded-3xl p-7"><p class="text-gold text-sm">Product</p><h3 class="mt-3 text-xl font-bold">新產地與規格更新</h3></article><article class="reveal glass rounded-3xl p-7"><p class="text-gold text-sm">Brand</p><h3 class="mt-3 text-xl font-bold">Zeal Kingdom 品牌故事</h3></article></div></div></section>

    <section id="contact" class="py-24 px-5"><div class="max-w-7xl mx-auto grid lg:grid-cols-2 gap-10">
      <div class="reveal"><p class="text-gold tracking-widest font-semibold">CONTACT</p><h2 class="mt-4 text-5xl font-serif">讓我們為你挑選最好的肉品</h2><p class="mt-5 text-black/65">歡迎提供需求品項、規格、數量、產地偏好與交期，我們會協助評估合適方案。</p><div class="mt-8 grid gap-3 text-lg"><a href="https://instagram.com/zk.selection" class="hover:text-gold">Instagram｜@zk.selection</a><a href="mailto:hello@zealkingdom.com" class="hover:text-gold">Email｜hello@zealkingdom.com</a><a href="tel:+886-000-000-000" class="hover:text-gold">Phone｜+886-000-000-000</a><a href="#" class="hover:text-gold">LINE｜請放入官方帳號連結</a></div></div>
      <form class="reveal bg-white rounded-[2rem] p-7 shadow-soft grid gap-4" onsubmit="event.preventDefault(); alert('已送出需求示範。請串接 Formspree / Google Form / 後端 API 後正式收件。')">
        <input required class="rounded-2xl border border-black/10 p-4" placeholder="公司名稱 / 姓名"><input required type="email" class="rounded-2xl border border-black/10 p-4" placeholder="Email"><input class="rounded-2xl border border-black/10 p-4" placeholder="電話 / LINE"><textarea rows="5" class="rounded-2xl border border-black/10 p-4" placeholder="請描述需求：品項、規格、數量、產地、交期"></textarea><button class="rounded-full bg-ink text-white py-4 font-bold hover:bg-gold hover:text-ink transition">送出詢價</button>
      </form>
    </div></section>
  </main>
  <footer class="bg-ink text-white px-5 py-10"><div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between gap-4 text-sm text-white/55"><p>© <span id="year"></span> Zeal Kingdom｜肉領域. All Rights Reserved.</p><p>Built on Passion for Quality.</p></div></footer>
  <script src="assets/app.js"></script>
</body>
</html>
