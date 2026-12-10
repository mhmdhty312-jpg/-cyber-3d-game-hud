<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>متجر النخبة | واجهة المتجر التفاعلية وزر القنص</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-primary: #070b14;
      --bg-secondary: #0f172a;
      --bg-card: rgba(15, 23, 42, 0.78);
      --border-glow: rgba(0, 245, 212, 0.25);
      --accent-cyan: #00f5d4;
      --accent-green: #10b981;
      --accent-gold: #f59e0b;
      --accent-snipe: #ff2a5f;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --shadow-neon: 0 0 25px rgba(0, 245, 212, 0.2);
      --shadow-snipe: 0 0 28px rgba(255, 42, 95, 0.45);
      --radius-lg: 20px;
      --radius-md: 14px;
      --transition: all 0.28s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Cairo', sans-serif;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background-color: var(--bg-primary);
      color: var(--text-main);
      background-image:
        radial-gradient(circle at 15% 15%, rgba(0, 245, 212, 0.08), transparent 35%),
        radial-gradient(circle at 85% 20%, rgba(16, 185, 129, 0.08), transparent 40%),
        linear-gradient(180deg, #070b14 0%, #0b1120 100%);
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Navigation */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(7, 11, 20, 0.85);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }

    .nav-container {
      max-width: 1240px;
      margin: 0 auto;
      padding: 14px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      text-decoration: none;
      color: var(--text-main);
    }

    .brand-badge {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--accent-cyan), var(--accent-green));
      display: grid;
      place-items: center;
      color: #041014;
      font-weight: 900;
      font-size: 1.2rem;
      box-shadow: var(--shadow-neon);
    }

    .brand-text h1 {
      font-size: 1.25rem;
      font-weight: 800;
      line-height: 1.1;
    }

    .brand-text span {
      font-size: 0.78rem;
      color: var(--accent-cyan);
      display: block;
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 24px;
    }

    .nav-links a {
      color: var(--text-muted);
      text-decoration: none;
      font-weight: 600;
      font-size: 0.95rem;
      transition: var(--transition);
    }

    .nav-links a:hover {
      color: var(--accent-cyan);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .snipe-nav-btn {
      position: relative;
      background: rgba(255, 42, 95, 0.14);
      border: 1px solid rgba(255, 42, 95, 0.5);
      color: #fff;
      padding: 8px 14px;
      border-radius: 12px;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 800;
      font-size: 0.9rem;
      transition: var(--transition);
    }

    .snipe-nav-btn:hover {
      background: rgba(255, 42, 95, 0.25);
      box-shadow: var(--shadow-snipe);
      transform: translateY(-2px);
    }

    .snipe-nav-btn img {
      width: 24px;
      height: 24px;
      object-fit: contain;
      border-radius: 50%;
    }

    .cart-btn {
      position: relative;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid var(--border-glow);
      color: var(--text-main);
      padding: 10px 16px;
      border-radius: 12px;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 700;
      font-size: 0.95rem;
      transition: var(--transition);
    }

    .cart-btn:hover {
      border-color: var(--accent-cyan);
      box-shadow: var(--shadow-neon);
      transform: translateY(-2px);
    }

    .cart-count {
      background: var(--accent-cyan);
      color: #041014;
      font-weight: 900;
      font-size: 0.8rem;
      min-width: 22px;
      height: 22px;
      border-radius: 999px;
      display: grid;
      place-items: center;
      padding: 0 6px;
    }

    /* Hero Storefront Section */
    .hero {
      max-width: 1240px;
      margin: 28px auto 48px;
      padding: 0 20px;
    }

    .hero-card {
      background: linear-gradient(135deg, rgba(15, 23, 42, 0.92), rgba(7, 11, 20, 0.96));
      border: 1px solid var(--border-glow);
      border-radius: 26px;
      padding: 32px;
      display: grid;
      grid-template-columns: 1.05fr 1fr;
      gap: 32px;
      align-items: center;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.55), var(--shadow-neon);
      position: relative;
      overflow: hidden;
    }

    .hero-card::before {
      content: "";
      position: absolute;
      top: -60px;
      left: -60px;
      width: 220px;
      height: 220px;
      background: radial-gradient(circle, rgba(0, 245, 212, 0.18), transparent 70%);
      pointer-events: none;
    }

    .hero-tag {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(0, 245, 212, 0.12);
      border: 1px solid rgba(0, 245, 212, 0.35);
      color: var(--accent-cyan);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 700;
      margin-bottom: 16px;
    }

    .hero-content h2 {
      font-size: clamp(1.8rem, 3.2vw, 2.75rem);
      font-weight: 900;
      line-height: 1.25;
      margin-bottom: 14px;
    }

    .hero-content h2 span {
      background: linear-gradient(90deg, var(--accent-cyan), var(--accent-green));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero-content p {
      color: var(--text-muted);
      font-size: 1.05rem;
      line-height: 1.75;
      margin-bottom: 24px;
      max-width: 540px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin-bottom: 28px;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--accent-cyan), var(--accent-green));
      color: #041014;
      border: none;
      padding: 13px 26px;
      border-radius: 14px;
      font-weight: 800;
      font-size: 1rem;
      cursor: pointer;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      box-shadow: var(--shadow-neon);
      transition: var(--transition);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      filter: brightness(1.08);
    }

    .btn-snipe-hero {
      background: linear-gradient(135deg, #ff2a5f, #be123c);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.25);
      padding: 12px 22px;
      border-radius: 14px;
      font-weight: 800;
      font-size: 1rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      box-shadow: var(--shadow-snipe);
      transition: var(--transition);
    }

    .btn-snipe-hero:hover {
      transform: translateY(-2px) scale(1.02);
      filter: brightness(1.1);
    }

    .btn-snipe-hero img {
      width: 28px;
      height: 28px;
      object-fit: contain;
      border-radius: 50%;
      background: rgba(0, 0, 0, 0.25);
      padding: 2px;
    }

    .hero-stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 14px;
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      padding-top: 20px;
    }

    .stat-item strong {
      display: block;
      font-size: 1.3rem;
      font-weight: 900;
      color: var(--accent-cyan);
    }

    .stat-item span {
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    /* Storefront Image Showcase */
    .storefront-showcase {
      position: relative;
      border-radius: 22px;
      padding: 12px;
      background: linear-gradient(145deg, rgba(0, 245, 212, 0.22), rgba(15, 23, 42, 0.6));
      border: 1px solid rgba(0, 245, 212, 0.4);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
    }

    .storefront-image-wrapper {
      position: relative;
      border-radius: 16px;
      overflow: hidden;
      background: #050811;
      aspect-ratio: 4 / 3;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .storefront-image-wrapper img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      transition: transform 0.6s ease;
    }

    .storefront-showcase:hover .storefront-image-wrapper img {
      transform: scale(1.04);
    }

    .storefront-badge-overlay {
      position: absolute;
      bottom: 14px;
      right: 14px;
      left: 14px;
      background: rgba(7, 11, 20, 0.82);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(0, 245, 212, 0.3);
      border-radius: 14px;
      padding: 12px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .storefront-badge-overlay div strong {
      display: block;
      font-size: 0.95rem;
      color: #fff;
    }

    .storefront-badge-overlay div span {
      font-size: 0.8rem;
      color: var(--accent-cyan);
    }

    .live-dot {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--accent-green);
      background: rgba(16, 185, 129, 0.15);
      padding: 5px 10px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .live-dot::before {
      content: "";
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent-green);
      box-shadow: 0 0 10px var(--accent-green);
      animation: pulse 1.5s infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.4; transform: scale(1.3); }
    }

    /* Floating Snipe Button (الزر الجديد في مكان زر القنص) */
    .floating-snipe-container {
      position: fixed;
      bottom: 24px;
      left: 24px;
      z-index: 9999;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    .floating-snipe-btn {
      position: relative;
      width: 78px;
      height: 78px;
      border-radius: 50%;
      border: 2px solid var(--accent-snipe);
      background: radial-gradient(circle, rgba(255, 42, 95, 0.25) 0%, rgba(7, 11, 20, 0.96) 75%);
      box-shadow: 0 0 0 6px rgba(255, 42, 95, 0.14), var(--shadow-snipe);
      cursor: pointer;
      display: grid;
      place-items: center;
      padding: 8px;
      transition: var(--transition);
      animation: snipeFloat 3s ease-in-out infinite;
    }

    .floating-snipe-btn:hover {
      transform: scale(1.1) rotate(-4deg);
      border-color: var(--accent-cyan);
      box-shadow: 0 0 0 8px rgba(0, 245, 212, 0.18), 0 0 35px rgba(255, 42, 95, 0.75);
    }

    .floating-snipe-btn:active {
      transform: scale(0.92);
    }

    .floating-snipe-btn img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      border-radius: 50%;
      filter: drop-shadow(0 0 8px rgba(255, 42, 95, 0.7));
      pointer-events: none;
    }

    .snipe-ring {
      position: absolute;
      inset: -8px;
      border-radius: 50%;
      border: 2px dashed rgba(255, 42, 95, 0.65);
      animation: spinSlow 9s linear infinite;
      pointer-events: none;
    }

    .floating-snipe-label {
      background: rgba(7, 11, 20, 0.92);
      border: 1px solid rgba(255, 42, 95, 0.5);
      color: #fff;
      font-size: 0.8rem;
      font-weight: 800;
      padding: 4px 12px;
      border-radius: 999px;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.5);
      white-space: nowrap;
      pointer-events: none;
    }

    @keyframes snipeFloat {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-6px); }
    }

    @keyframes spinSlow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    /* Store Section */
    .store-section {
      max-width: 1240px;
      margin: 0 auto 80px;
      padding: 0 20px;
    }

    .section-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      margin-bottom: 28px;
    }

    .section-header h3 {
      font-size: 1.7rem;
      font-weight: 900;
    }

    .section-header p {
      color: var(--text-muted);
      font-size: 0.95rem;
    }

    .controls-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      margin-bottom: 28px;
    }

    .filter-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .filter-btn {
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid rgba(255, 255, 255, 0.1);
      color: var(--text-muted);
      padding: 9px 18px;
      border-radius: 12px;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
      transition: var(--transition);
    }

    .filter-btn:hover,
    .filter-btn.active {
      background: rgba(0, 245, 212, 0.15);
      border-color: var(--accent-cyan);
      color: var(--accent-cyan);
    }

    .search-box {
      position: relative;
      min-width: 260px;
      flex: 1;
      max-width: 340px;
    }

    .search-box input {
      width: 100%;
      background: rgba(15, 23, 42, 0.9);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 12px;
      padding: 10px 16px;
      color: var(--text-main);
      font-size: 0.95rem;
      outline: none;
      transition: var(--transition);
    }

    .search-box input:focus {
      border-color: var(--accent-cyan);
      box-shadow: var(--shadow-neon);
    }

    /* Products Grid */
    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));
      gap: 22px;
    }

    .product-card {
      background: var(--bg-card);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: var(--radius-lg);
      padding: 18px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: var(--transition);
      position: relative;
      overflow: hidden;
    }

    .product-card:hover {
      transform: translateY(-6px);
      border-color: rgba(0, 245, 212, 0.45);
      box-shadow: 0 18px 36px rgba(0, 0, 0, 0.45), var(--shadow-neon);
    }

    .product-badge {
      position: absolute;
      top: 14px;
      right: 14px;
      background: rgba(0, 245, 212, 0.18);
      color: var(--accent-cyan);
      border: 1px solid rgba(0, 245, 212, 0.4);
      font-size: 0.75rem;
      font-weight: 800;
      padding: 4px 10px;
      border-radius: 999px;
      z-index: 2;
    }

    .product-visual {
      height: 165px;
      border-radius: var(--radius-md);
      background: linear-gradient(135deg, rgba(30, 41, 59, 0.75), rgba(15, 23, 42, 0.95));
      display: grid;
      place-items: center;
      font-size: 3.4rem;
      margin-bottom: 16px;
      position: relative;
      cursor: pointer;
      border: 1px solid rgba(255, 255, 255, 0.05);
    }

    .product-category {
      font-size: 0.8rem;
      color: var(--accent-green);
      font-weight: 700;
      margin-bottom: 4px;
    }

    .product-title {
      font-size: 1.12rem;
      font-weight: 800;
      margin-bottom: 8px;
      color: var(--text-main);
    }

    .product-desc {
      font-size: 0.88rem;
      color: var(--text-muted);
      line-height: 1.6;
      margin-bottom: 16px;
    }

    .product-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding-top: 14px;
      border-top: 1px solid rgba(255, 255, 255, 0.07);
    }

    .price-box {
      display: flex;
      flex-direction: column;
    }

    .price-current {
      font-size: 1.2rem;
      font-weight: 900;
      color: var(--accent-cyan);
    }

    .price-old {
      font-size: 0.8rem;
      color: var(--text-muted);
      text-decoration: line-through;
    }

    .card-actions {
      display: flex;
      gap: 8px;
    }

    .btn-icon {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.12);
      color: var(--text-main);
      width: 40px;
      height: 40px;
      border-radius: 12px;
      cursor: pointer;
      display: grid;
      place-items: center;
      font-size: 1rem;
      transition: var(--transition);
    }

    .btn-icon:hover {
      border-color: var(--accent-cyan);
      color: var(--accent-cyan);
    }

    .btn-add {
      background: linear-gradient(135deg, var(--accent-cyan), var(--accent-green));
      color: #041014;
      border: none;
      padding: 0 16px;
      height: 40px;
      border-radius: 12px;
      font-weight: 800;
      font-size: 0.9rem;
      cursor: pointer;
      transition: var(--transition);
    }

    .btn-add:hover {
      filter: brightness(1.1);
      transform: scale(1.03);
    }

    /* Cart Drawer */
    .drawer-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 23, 0.72);
      backdrop-filter: blur(6px);
      z-index: 200;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s ease;
    }

    .drawer-backdrop.open {
      opacity: 1;
      pointer-events: auto;
    }

    .cart-drawer {
      position: fixed;
      top: 0;
      left: 0;
      width: min(420px, 92vw);
      height: 100vh;
      background: #0b1120;
      border-right: 1px solid var(--border-glow);
      z-index: 210;
      display: flex;
      flex-direction: column;
      transform: translateX(-100%);
      transition: transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
      box-shadow: 20px 0 60px rgba(0, 0, 0, 0.7);
    }

    .cart-drawer.open {
      transform: translateX(0);
    }

    .drawer-header {
      padding: 20px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .drawer-header h4 {
      font-size: 1.2rem;
      font-weight: 800;
    }

    .close-btn {
      background: rgba(255, 255, 255, 0.07);
      border: none;
      color: var(--text-main);
      width: 36px;
      height: 36px;
      border-radius: 10px;
      cursor: pointer;
      font-size: 1.1rem;
    }

    .cart-items {
      flex: 1;
      overflow-y: auto;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .cart-item {
      background: rgba(15, 23, 42, 0.85);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 14px;
      padding: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .cart-item-info {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .cart-item-emoji {
      width: 46px;
      height: 46px;
      border-radius: 12px;
      background: rgba(0, 245, 212, 0.1);
      display: grid;
      place-items: center;
      font-size: 1.5rem;
    }

    .cart-item-title {
      font-weight: 700;
      font-size: 0.95rem;
    }

    .cart-item-price {
      color: var(--accent-cyan);
      font-size: 0.85rem;
      font-weight: 700;
    }

    .qty-controls {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .qty-btn {
      width: 28px;
      height: 28px;
      border-radius: 8px;
      border: 1px solid rgba(255, 255, 255, 0.14);
      background: rgba(255, 255, 255, 0.05);
      color: var(--text-main);
      cursor: pointer;
      font-weight: 800;
    }

    .drawer-footer {
      padding: 20px;
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      background: rgba(7, 11, 20, 0.95);
    }

    .total-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
      font-size: 1.1rem;
      font-weight: 800;
    }

    .total-row span:last-child {
      color: var(--accent-cyan);
      font-size: 1.35rem;
    }

    /* Quick View & Snipe Modals */
    .modal {
      position: fixed;
      inset: 0;
      z-index: 250;
      display: grid;
      place-items: center;
      padding: 20px;
      background: rgba(2, 6, 23, 0.82);
      backdrop-filter: blur(8px);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }

    .modal.open {
      opacity: 1;
      pointer-events: auto;
    }

    .modal-card {
      background: #0f172a;
      border: 1px solid var(--border-glow);
      border-radius: 22px;
      max-width: 480px;
      width: 100%;
      padding: 26px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.75);
      position: relative;
      text-align: center;
    }

    .snipe-modal-card {
      border-color: rgba(255, 42, 95, 0.65);
      box-shadow: 0 0 50px rgba(255, 42, 95, 0.35);
      background: radial-gradient(circle at top, rgba(255, 42, 95, 0.16), #0f172a 65%);
    }

    .snipe-target-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(255, 42, 95, 0.2);
      border: 1px solid var(--accent-snipe);
      color: #ff8fa8;
      padding: 5px 14px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 800;
      margin-bottom: 14px;
    }

    .snipe-modal-icon {
      width: 86px;
      height: 86px;
      margin: 0 auto 14px;
      border-radius: 50%;
      border: 2px solid var(--accent-snipe);
      padding: 8px;
      background: rgba(7, 11, 20, 0.9);
      box-shadow: var(--shadow-snipe);
      display: grid;
      place-items: center;
    }

    .snipe-modal-icon img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      border-radius: 50%;
    }

    .modal-visual {
      height: 150px;
      border-radius: 16px;
      background: rgba(7, 11, 20, 0.8);
      display: grid;
      place-items: center;
      font-size: 4rem;
      margin-bottom: 18px;
    }

    /* Crosshair flash effect on snipe click */
    .snipe-flash {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 400;
      border: 4px solid var(--accent-snipe);
      box-shadow: inset 0 0 80px rgba(255, 42, 95, 0.55);
      opacity: 0;
      transition: opacity 0.25s ease;
    }

    .snipe-flash.active {
      opacity: 1;
    }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background: #0f172a;
      border: 1px solid var(--accent-cyan);
      color: var(--text-main);
      padding: 12px 20px;
      border-radius: 14px;
      font-weight: 700;
      box-shadow: var(--shadow-neon);
      z-index: 300;
      transform: translateY(120%);
      opacity: 0;
      transition: var(--transition);
    }

    .toast.show {
      transform: translateY(0);
      opacity: 1;
    }

    footer {
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      padding: 28px 20px;
      text-align: center;
      color: var(--text-muted);
      font-size: 0.9rem;
    }

    @media (max-width: 900px) {
      .hero-card {
        grid-template-columns: 1fr;
        padding: 22px;
      }
      .nav-links {
        display: none;
      }
      .floating-snipe-btn {
        width: 68px;
        height: 68px;
      }
    }
  </style>
</head>
<body>

  <div class="snipe-flash" id="snipeFlash"></div>

  <header>
    <div class="nav-container">
      <a href="#" class="brand">
        <div class="brand-badge">م</div>
        <div class="brand-text">
          <h1>متجر النخبة</h1>
          <span>واجهة التسوق الذكية</span>
        </div>
      </a>

      <nav class="nav-links">
        <a href="#hero">الواجهة الرئيسية</a>
        <a href="#products">المنتجات</a>
        <a href="#offers">العروض الحصرية</a>
      </nav>

      <div class="nav-actions">
        <button class="snipe-nav-btn" onclick="triggerSnipe()" title="اقتناص العرض الفوري">
          <img
            src="https://i.ibb.co/pjPswNfL/file-0000000005ec82439dcc2ffc16bc2919.png"
            alt="زر القنص"
            onerror="this.replaceWith(document.createTextNode('🎯'))"
          />
          <span>زر القنص</span>
        </button>

        <button class="cart-btn" onclick="toggleCart(true)">
          <span>🛒 السلة</span>
          <span class="cart-count" id="cartCount">0</span>
        </button>
      </div>
    </div>
  </header>

  <main>
    <!-- Hero Storefront Section -->
    <section class="hero" id="hero">
      <div class="hero-card">
        <div class="hero-content">
          <div class="hero-tag">✨ واجهة المتجر الرسمية المحدثة</div>
          <h2>أهلاً بك في <span>متجر النخبة</span> — وجهتك الأولى للعروض المختارة</h2>
          <p>
            استكشف واجهة متجرنا التفاعلية الجديدة المصممة لتمنحك تجربة تسوق سريعة، واضحة، ومباشرة. تصفح المنتجات المميزة أو اضغط على <strong>زر القنص</strong> لاقتناص صفقة خاطفة بخصم فوري.
          </p>

          <div class="hero-actions">
            <a href="#products" class="btn-primary">تصفح المتجر الآن ⚡</a>
            <button class="btn-snipe-hero" onclick="triggerSnipe()">
              <img
                src="https://i.ibb.co/pjPswNfL/file-0000000005ec82439dcc2ffc16bc2919.png"
                alt="أيقونة القنص"
                onerror="this.replaceWith(document.createTextNode('🎯'))"
              />
              <span>اقنص عرض اليوم (-40%)</span>
            </button>
          </div>

          <div class="hero-stats">
            <div class="stat-item">
              <strong>+150</strong>
              <span>منتج متوفر</span>
            </div>
            <div class="stat-item">
              <strong>24/7</strong>
              <span>دعم وتسليم فوري</span>
            </div>
            <div class="stat-item">
              <strong>4.9 ★</strong>
              <span>تقييم العملاء</span>
            </div>
          </div>
        </div>

        <!-- Storefront Image Showcase -->
        <div class="storefront-showcase">
          <div class="storefront-image-wrapper">
            <img
              src="https://i.ibb.co/8nfgbrKk/file-0000000099c48210a478091a8ba05d58.png"
              alt="واجهة المتجر الرئيسية"
              loading="eager"
            />
            <div class="storefront-badge-overlay">
              <div>
                <strong>واجهة المتجر الرئيسية</strong>
                <span>تصميم عصري وتجربة تفاعلية متكاملة</span>
              </div>
              <span class="live-dot">مفتوح الآن</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Store Catalog Section -->
    <section class="store-section" id="products">
      <div class="section-header" id="offers">
        <div>
          <h3>معرض المنتجات والعروض</h3>
          <p>اختر الفئة المناسبة أو ابحث مباشرة عن المنتج الذي تريده</p>
        </div>
      </div>

      <div class="controls-bar">
        <div class="filter-tabs" id="filterTabs">
          <button class="filter-btn active" data-category="all">الكل</button>
          <button class="filter-btn" data-category="tech">إلكترونيات</button>
          <button class="filter-btn" data-category="gaming">ألعاب وإكسسوارات</button>
          <button class="filter-btn" data-category="digital">باقات رقمية</button>
        </div>

        <div class="search-box">
          <input type="text" id="searchInput" placeholder="ابحث عن منتج..." />
        </div>
      </div>

      <div class="products-grid" id="productsGrid"></div>
    </section>
  </main>

  <!-- الزر الجديد في مكان زر القنص -->
  <div class="floating-snipe-container" id="snipeButtonSlot">
    <button class="floating-snipe-btn" onclick="triggerSnipe()" aria-label="زر القنص الجديد">
      <span class="snipe-ring"></span>
      <img
        src="https://i.ibb.co/pjPswNfL/file-0000000005ec82439dcc2ffc16bc2919.png"
        alt="زر القنص الجديد"
        onerror="this.style.display='none'; this.parentElement.insertAdjacentHTML('beforeend','<span style=&quot;font-size:2rem;line-height:1;&quot;>🎯</span>');"
      />
    </button>
    <span class="floating-snipe-label">🎯 زر القنص</span>
  </div>

  <!-- Cart Drawer -->
  <div class="drawer-backdrop" id="drawerBackdrop" onclick="toggleCart(false)"></div>
  <aside class="cart-drawer" id="cartDrawer">
    <div class="drawer-header">
      <h4>🛒 سلة المشتريات</h4>
      <button class="close-btn" onclick="toggleCart(false)">✕</button>
    </div>
    <div class="cart-items" id="cartItems"></div>
    <div class="drawer-footer">
      <div class="total-row">
        <span>الإجمالي:</span>
        <span id="cartTotal">0 د.ج</span>
      </div>
      <button class="btn-primary" style="width: 100%; justify-content: center;" onclick="checkout()">
        إتمام الطلب الآن
      </button>
    </div>
  </aside>

  <!-- Quick View Modal -->
  <div class="modal" id="quickViewModal" onclick="closeModal(event)">
    <div class="modal-card">
      <button class="close-btn" style="position: absolute; top: 16px; left: 16px;" onclick="closeQuickView()">✕</button>
      <div class="modal-visual" id="modalEmoji">📦</div>
      <span class="product-category" id="modalCategory">الفئة</span>
      <h3 id="modalTitle" style="margin: 6px 0 10px; font-size: 1.4rem;">اسم المنتج</h3>
      <p id="modalDesc" style="color: var(--text-muted); line-height: 1.7; margin-bottom: 18px;">وصف المنتج</p>
      <div style="display: flex; align-items: center; justify-content: space-between; gap: 12px;">
        <strong id="modalPrice" style="font-size: 1.35rem; color: var(--accent-cyan);">0 د.ج</strong>
        <button class="btn-primary" id="modalAddBtn">أضف إلى السلة</button>
      </div>
    </div>
  </div>

  <!-- Snipe Deal Modal (نافذة القنص الفوري) -->
  <div class="modal" id="snipeModal" onclick="closeSnipeModalEvent(event)">
    <div class="modal-card snipe-modal-card">
      <button class="close-btn" style="position: absolute; top: 16px; left: 16px;" onclick="closeSnipeModal()">✕</button>
      <div class="snipe-target-badge">🎯 تم تحديد الهدف بنجاح — خصم القنص 40%</div>
      <div class="snipe-modal-icon">
        <img
          src="https://i.ibb.co/pjPswNfL/file-0000000005ec82439dcc2ffc16bc2919.png"
          alt="هدف القنص"
          onerror="this.replaceWith(document.createTextNode('🎯'))"
        />
      </div>
      <div id="snipeTargetEmoji" style="font-size: 2.6rem; margin-bottom: 6px;">🎧</div>
      <h3 id="snipeTargetTitle" style="font-size: 1.35rem; font-weight: 900; margin-bottom: 6px;">اسم العرض</h3>
      <p id="snipeTargetDesc" style="color: var(--text-muted); font-size: 0.92rem; line-height: 1.6; margin-bottom: 14px;">
        وصف العرض
      </p>
      <div style="display: flex; justify-content: center; align-items: baseline; gap: 12px; margin-bottom: 18px;">
        <span id="snipeNewPrice" style="font-size: 1.55rem; font-weight: 900; color: var(--accent-cyan);">0 د.ج</span>
        <span id="snipeOldPrice" style="font-size: 1rem; color: var(--text-muted); text-decoration: line-through;">0 د.ج</span>
      </div>
      <div style="display: flex; gap: 10px; justify-content: center;">
        <button class="btn-snipe-hero" id="snipeClaimBtn" style="flex: 1; justify-content: center;">
          🎯 اقتنص العرض وأضفه للسلة
        </button>
        <button class="btn-icon" onclick="rollSnipeTarget()" title="تغيير الهدف" style="width: 48px; height: 48px;">
          🔄
        </button>
      </div>
    </div>
  </div>

  <div class="toast" id="toast">تمت الإضافة إلى السلة!</div>

  <footer>
    جميع الحقوق محفوظة © 2026 — متجر النخبة التفاعلي
  </footer>

  <script>
    const products = [
      {
        id: 1,
        title: "سماعة ألعاب محيطية Pro",
        category: "gaming",
        categoryLabel: "ألعاب وإكسسوارات",
        price: 6500,
        oldPrice: 8200,
        emoji: "🎧",
        badge: "الأكثر مبيعاً",
        desc: "صوت محيطي فائق الدقة مع ميكروفون عازل للضوضاء وإضاءة LED مريحة للجلسات الطويلة."
      },
      {
        id: 2,
        title: "ساعة ذكية رياضية Ultra",
        category: "tech",
        categoryLabel: "إلكترونيات",
        price: 9800,
        oldPrice: 12000,
        emoji: "⌚",
        badge: "جديد",
        desc: "شاشة AMOLED عالية السطوع، مقاومة للماء، وتتبع شامل للنشاط والنبض مع بطارية تدوم 10 أيام."
      },
      {
        id: 3,
        title: "بطاقة شحن رقمية فورية",
        category: "digital",
        categoryLabel: "باقات رقمية",
        price: 2500,
        oldPrice: null,
        emoji: "💳",
        badge: "تسليم فوري",
        desc: "كود رقمي يصلك مباشرة بعد الطلب لشحن رصيدك في الألعاب والمنصات الرقمية بأمان تام."
      },
      {
        id: 4,
        title: "لوحة مفاتيح ميكانيكية RGB",
        category: "gaming",
        categoryLabel: "ألعاب وإكسسوارات",
        price: 8900,
        oldPrice: 10500,
        emoji: "⌨️",
        badge: "خصم خاص",
        desc: "مفاتيح سريعة الاستجابة مع إضاءة قابلة للتخصيص وهيكل معدني متين للأداء الاحترافي."
      },
      {
        id: 5,
        title: "شاحن سريع 65W متعدد المنافذ",
        category: "tech",
        categoryLabel: "إلكترونيات",
        price: 4200,
        oldPrice: 5000,
        emoji: "🔌",
        badge: "عملي",
        desc: "يدعم الشحن السريع للهواتف والأجهزة اللوحية والحواسيب المحمولة بحماية ذكية من الحرارة."
      },
      {
        id: 6,
        title: "حزمة اشتراك VIP الشهرية",
        category: "digital",
        categoryLabel: "باقات رقمية",
        price: 3500,
        oldPrice: 4800,
        emoji: "👑",
        badge: "VIP",
        desc: "احصل على خصومات حصرية وأولوية في العروض الجديدة ومكافآت شهرية داخل المتجر."
      }
    ];

    let cart = [];
    let currentCategory = "all";
    let searchQuery = "";
    let currentSnipedItem = null;

    const productsGrid = document.getElementById("productsGrid");
    const cartCount = document.getElementById("cartCount");
    const cartItems = document.getElementById("cartItems");
    const cartTotal = document.getElementById("cartTotal");

    function formatPrice(num) {
      return num.toLocaleString("ar-DZ") + " د.ج";
    }

    function renderProducts() {
      const filtered = products.filter((p) => {
        const matchCat = currentCategory === "all" || p.category === currentCategory;
        const matchSearch =
          p.title.toLowerCase().includes(searchQuery.toLowerCase()) ||
          p.desc.toLowerCase().includes(searchQuery.toLowerCase());
        return matchCat && matchSearch;
      });

      if (filtered.length === 0) {
        productsGrid.innerHTML = `
          <div style="grid-column: 1 / -1; text-align: center; padding: 48px; color: var(--text-muted);">
            لا توجد منتجات مطابقة لبحثك حالياً.
          </div>
        `;
        return;
      }

      productsGrid.innerHTML = filtered
        .map(
          (product) => `
        <article class="product-card">
          ${product.badge ? `<span class="product-badge">${product.badge}</span>` : ""}
          <div>
            <div class="product-visual" onclick="openQuickView(${product.id})" title="معاينة سريعة">
              ${product.emoji}
            </div>
            <div class="product-category">${product.categoryLabel}</div>
            <h4 class="product-title">${product.title}</h4>
            <p class="product-desc">${product.desc}</p>
          </div>
          <div class="product-footer">
            <div class="price-box">
              <span class="price-current">${formatPrice(product.price)}</span>
              ${product.oldPrice ? `<span class="price-old">${formatPrice(product.oldPrice)}</span>` : ""}
            </div>
            <div class="card-actions">
              <button class="btn-icon" onclick="openQuickView(${product.id})" title="تفاصيل المنتج">👁️</button>
              <button class="btn-add" onclick="addToCart(${product.id})">+ أضف</button>
            </div>
          </div>
        </article>
      `
        )
        .join("");
    }

    function addToCart(id) {
      const product = products.find((p) => p.id === id);
      if (!product) return;

      const existing = cart.find((item) => item.id === id);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartUI();
      showToast(`تمت إضافة "${product.title}" إلى السلة`);
    }

    function changeQty(id, delta) {
      const index = cart.findIndex((item) => item.id === id);
      if (index === -1) return;

      cart[index].qty += delta;
      if (cart[index].qty <= 0) {
        cart.splice(index, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalAmount = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      cartCount.textContent = totalQty;
      cartTotal.textContent = formatPrice(totalAmount);

      if (cart.length === 0) {
        cartItems.innerHTML = `
          <div style="text-align: center; color: var(--text-muted); padding: 48px 16px;">
            سلة المشتريات فارغة حالياً.<br/>ابدأ بإضافة المنتجات من الواجهة أو استخدم زر القنص!
          </div>
        `;
        return;
      }

      cartItems.innerHTML = cart
        .map(
          (item) => `
        <div class="cart-item">
          <div class="cart-item-info">
            <div class="cart-item-emoji">${item.emoji}</div>
            <div>
              <div class="cart-item-title">${item.title}</div>
              <div class="cart-item-price">${formatPrice(item.price * item.qty)}</div>
            </div>
          </div>
          <div class="qty-controls">
            <button class="qty-btn" onclick="changeQty(${item.id}, -1)">-</button>
            <span>${item.qty}</span>
            <button class="qty-btn" onclick="changeQty(${item.id}, 1)">+</button>
          </div>
        </div>
      `
        )
        .join("");
    }

    function toggleCart(open) {
      document.getElementById("cartDrawer").classList.toggle("open", open);
      document.getElementById("drawerBackdrop").classList.toggle("open", open);
    }

    function openQuickView(id) {
      const p = products.find((item) => item.id === id);
      if (!p) return;

      document.getElementById("modalEmoji").textContent = p.emoji;
      document.getElementById("modalCategory").textContent = p.categoryLabel;
      document.getElementById("modalTitle").textContent = p.title;
      document.getElementById("modalDesc").textContent = p.desc;
      document.getElementById("modalPrice").textContent = formatPrice(p.price);

      const addBtn = document.getElementById("modalAddBtn");
      addBtn.onclick = () => {
        addToCart(p.id);
        closeQuickView();
      };

      document.getElementById("quickViewModal").classList.add("open");
    }

    function closeQuickView() {
      document.getElementById("quickViewModal").classList.remove("open");
    }

    function closeModal(event) {
      if (event.target.id === "quickViewModal") {
        closeQuickView();
      }
    }

    /* Snipe Button Logic (منطق زر القنص) */
    function playSnipeSound() {
      try {
        const ctx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = "triangle";
        osc.frequency.setValueAtTime(880, ctx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(220, ctx.currentTime + 0.14);
        gain.gain.setValueAtTime(0.18, ctx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.15);
        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start();
        osc.stop(ctx.currentTime + 0.15);
      } catch (e) {}
    }

    function rollSnipeTarget() {
      const randomProduct = products[Math.floor(Math.random() * products.length)];
      const discountedPrice = Math.round((randomProduct.price * 0.6) / 100) * 100;

      currentSnipedItem = {
        id: 900 + randomProduct.id,
        title: `🎯 [قنص -40%] ${randomProduct.title}`,
        category: randomProduct.category,
        categoryLabel: "عرض القنص الخاطف",
        price: discountedPrice,
        oldPrice: randomProduct.price,
        emoji: randomProduct.emoji,
        desc: randomProduct.desc
      };

      document.getElementById("snipeTargetEmoji").textContent = currentSnipedItem.emoji;
      document.getElementById("snipeTargetTitle").textContent = randomProduct.title;
      document.getElementById("snipeTargetDesc").textContent = randomProduct.desc;
      document.getElementById("snipeNewPrice").textContent = formatPrice(discountedPrice);
      document.getElementById("snipeOldPrice").textContent = formatPrice(randomProduct.price);

      document.getElementById("snipeClaimBtn").onclick = () => {
        const existing = cart.find((item) => item.id === currentSnipedItem.id);
        if (existing) {
          existing.qty += 1;
        } else {
          cart.push({ ...currentSnipedItem, qty: 1 });
        }
        updateCartUI();
        closeSnipeModal();
        toggleCart(true);
        showToast("🎯 تم اقتناص العرض وإضافته للسلة بنجاح!");
      };
    }

    function triggerSnipe() {
      playSnipeSound();
      const flash = document.getElementById("snipeFlash");
      flash.classList.add("active");
      setTimeout(() => flash.classList.remove("active"), 220);

      rollSnipeTarget();
      document.getElementById("snipeModal").classList.add("open");
    }

    function closeSnipeModal() {
      document.getElementById("snipeModal").classList.remove("open");
    }

    function closeSnipeModalEvent(event) {
      if (event.target.id === "snipeModal") {
        closeSnipeModal();
      }
    }

    function checkout() {
      if (cart.length === 0) {
        showToast("السلة فارغة! أضف منتجات أولاً.");
        return;
      }
      cart = [];
      updateCartUI();
      toggleCart(false);
      showToast("🎉 تم إرسال طلبك بنجاح! شكراً لتسوقك معنا.");
    }

    let toastTimer;
    function showToast(msg) {
      const toast = document.getElementById("toast");
      toast.textContent = msg;
      toast.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.remove("show");
      }, 2800);
    }

    document.getElementById("filterTabs").addEventListener("click", (e) => {
      if (!e.target.classList.contains("filter-btn")) return;
      document.querySelectorAll(".filter-btn").forEach((b) => b.classList.remove("active"));
      e.target.classList.add("active");
      currentCategory = e.target.dataset.category;
      renderProducts();
    });

    document.getElementById("searchInput").addEventListener("input", (e) => {
      searchQuery = e.target.value;
      renderProducts();
    });

    renderProducts();
    updateCartUI();
  </script>
</body>
</html>
