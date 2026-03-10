<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Cups to Milliliters Converter</title>
  <meta name="description" content="Review the Terms and Conditions for using the Cups to Milliliters Converter — a free, client-side, no-warranty utility." />
  <meta property="og:title" content="Terms and Conditions | Cups to Milliliters Converter" />
  <meta property="og:description" content="Review the Terms and Conditions for using the Cups to Milliliters Converter — a free, client-side, no-warranty utility." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>Cups to Milliliters Converter</strong> (the “Service”), you agree to be bound by these Terms and Conditions (“Terms”). If you do not agree, you must not use the Service. These Terms constitute a legally binding agreement between you and the operator of this static site.</p>

    <h2>2. Description of Service</h2>
    <p>The Service is a <strong>free, client-side web utility</strong> that performs real-time, bidirectional conversion between US customary cups and milliliters using the factor 1 cup = 236.58824 ml. All processing occurs in your browser. <strong>No account, login, or personal information is required</strong>.</p>

    <h2>3. Permitted Use</h2>
    <p>You may use the Service for personal, non-commercial purposes including cooking, baking, recipe adaptation, education, and meal planning. You agree not to:</p>
    <ul>
      <li>Use the Service for any illegal or unauthorized purpose</li>
      <li>Attempt to reverse-engineer, copy, or redistribute the conversion logic for commercial gain</li>
      <li>Interfere with or disrupt the Service (though it is static and has no server to attack)</li>
      <li>Use automated means to access or scrape the site excessively</li>
    </ul>

    <h2>4. Accuracy & Reliability</h2>
    <p>The conversion factor is based on the <strong>standard US customary cup definition</strong>. Results are mathematically accurate to five decimal places within normal JavaScript floating-point limits. However, the Service is provided <strong>“as is”</strong> without any warranty of fitness for a particular purpose. Small rounding differences may occur when manually measuring ingredients.</p>

    <h2>5. No Warranty / Limitation of Liability</h2>
    <p><strong>To the fullest extent permitted by law</strong>, the Service is provided without warranties of any kind, express or implied. We are not liable for any damages arising from use or inability to use the Service, including but not limited to inaccurate conversions leading to recipe failure, food waste, or health issues. You use the Service at your own risk.</p>

    <h2>6. Intellectual Property</h2>
    <p>The design, layout, and conversion logic are owned by the site operator. You may not reproduce, distribute, or create derivative works for commercial purposes without permission. Personal use, bookmarking, and sharing links are permitted.</p>

    <h2>7. Third-Party Links & CDNs</h2>
    <p>The site may use public CDNs (e.g., for Bootstrap). We are not responsible for third-party content or services. Any external links are provided for convenience only.</p>

    <h2>8. Changes to Terms</h2>
    <p>We may revise these Terms at any time. The updated version will be posted here with a new effective date. Your continued use after changes constitutes acceptance.</p>

    <h2>9. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where the site operator resides, without regard to conflict of law principles.</p>

    <h2>10. Contact</h2>
    <p>For questions about these Terms, please use any contact method listed on the site (if provided).</p>

    <p class="italic-note">Thank you for using the <strong>Cups to Milliliters Converter</strong>. We hope it helps make your cooking more precise and enjoyable.</p>
  </article>
</div>

<style>
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-secondary);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--accent-secondary);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--secondary-bg);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-primary);
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: var(--text-primary);
  }
  .prose ul li::marker {
    color: var(--accent-primary);
  }
  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }


  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>