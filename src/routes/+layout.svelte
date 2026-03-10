<script lang="ts">
  import "../app.css";
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  const currentYear = new Date().getFullYear();
  let isDropdownOpen = false;

  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }

  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="custom-navbar fixed-top">
  <nav class="container d-flex justify-content-between align-items-center py-3">
    
    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none brand-group">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img" />
        <span class="brand-name ms-2">AxelBase</span>
      </a>

      <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="coffee-btn d-flex align-items-center gap-2"
          on:click={toggleDropdown}
        >
          <span class="d-none d-sm-inline">Buy me a coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="coffee-dropdown" transition:fly={{ y: 10, duration: 300 }}>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amt">$3</span> <small>Espresso</small>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amt">$5</span> <small>Latte</small>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amt">$10</span> <small>Coffee Beans</small>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown} class="custom-amt">
              Custom Amount
            </a>

            <a
              href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
              on:click={closeDropdown}
              class="custom-amount"
            >
              Bitcoin
            </a>


          </div>
        {/if}
      </div>
    </div>

    <ul class="nav-links d-none d-lg-flex m-0 list-unstyled">
      <li><a href="{base}/">Home</a></li>
      <li><a href="{base}/#about">About</a></li>
      <li><a href="{base}/#how-to-use">How to Use</a></li>
      <li><a href="{base}/#faq">FAQ</a></li>
      <li><a href="{base}/blog" class="blog-pill">Blog</a></li>
    </ul>
  </nav>
</header>

<main style="padding-top: 100px;">
  <slot />
</main>

<footer class="releative py-3 custom-footer">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
    <p class="m-0 footer-text">© {currentYear} AxelBase Cups to Milliliters Converter</p>
    <div class="d-flex gap-4">
      <a href="{base}/privacy" class="footer-link">Privacy</a>
      <a href="{base}/terms" class="footer-link">Terms</a>
    </div>
  </div>
</footer>

<style>
  .custom-navbar {
    background: rgba(255, 255, 255, 0.8);
    backdrop-filter: blur(15px);
    border-bottom: 1px solid rgba(35, 26, 36, 0.05);
    z-index: 1050;
  }

  .logo-img { height: 35px; transition: transform 0.3s ease; }
  .brand-group:hover .logo-img { transform: rotate(15deg) scale(1.1); }

  .brand-name {
    color: var(--brand-main);
    font-weight: 700;
    font-size: 1.4rem;
    letter-spacing: -0.5px;
  }

  /* Bubbly Coffee Button */
  .coffee-btn {
    background: var(--brand-main);
    color: white;
    border: none;
    padding: 8px 18px;
    border-radius: 50px;
    font-weight: 600;
    font-size: 0.9rem;
    transition: var(--transition-smooth);
  }
  .coffee-btn:hover {
    transform: scale(1.05);
    background: var(--brand-accent);
    box-shadow: 0 5px 15px rgba(35, 26, 36, 0.2);
  }

  .coffee-dropdown {
    position: absolute;
    top: calc(100% + 15px);
    left: 0;
    width: 200px;
    background: white;
    border-radius: 1.5rem;
    box-shadow: 0 15px 35px rgba(0,0,0,0.1);
    overflow: hidden;
    border: 1px solid rgba(0,0,0,0.05);
  }

  .coffee-dropdown a {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 12px 20px;
    color: var(--text-main);
    text-decoration: none;
    transition: background 0.2s;
  }

  .coffee-dropdown a:hover { background: #f8f9fa; color: var(--brand-main); }
  .amt { font-weight: 700; color: var(--brand-main); }
  .custom-amt { border-top: 1px solid #eee; font-weight: 600; }

  /* Nav Links */
  .nav-links { gap: 2.5rem; }
  .nav-links a {
    text-decoration: none;
    color: #666;
    font-weight: 500;
    font-size: 0.95rem;
    transition: color 0.3s;
  }
  .nav-links a:hover { color: var(--brand-main); }
  .blog-pill {
    background: rgba(35, 26, 36, 0.05);
    padding: 5px 15px;
    border-radius: 20px;
  }

  /* Footer */
  .custom-footer {
    background: var(--brand-main);
    color: white;
  }
  .footer-text { opacity: 0.8; font-size: 0.85rem; }
  .footer-link { color: white; text-decoration: none; font-size: 0.85rem; opacity: 0.7; transition: 0.3s; }
  .footer-link:hover { opacity: 1; }
</style>