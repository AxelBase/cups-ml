<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Cups to Milliliters Converter</title>
  <meta name="description" content="Read how the Cups to Milliliters Converter protects your privacy with a strict no-data-collection policy and fully client-side operation." />
  <meta property="og:title" content="Privacy Policy | Cups to Milliliters Converter" />
  <meta property="og:description" content="Read how the Cups to Milliliters Converter protects your privacy with a strict no-data-collection policy and fully client-side operation." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Cups to Milliliters Converter</strong>, a simple, static web utility for instant bidirectional conversion between US cups and milliliters. We are committed to <strong>maximum user privacy</strong>. This tool operates <strong>entirely in your browser</strong> with no server interaction, no data transmission, and <strong>no collection of any personal information</strong>. This Privacy Policy explains our practices clearly so you can use the converter with complete confidence.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>Because the converter is a <strong>purely client-side</strong> application, we do not collect, store, log, or process any data from you. Specifically, we do <strong>not</strong> collect:</p>
    <ul>
      <li><strong>Personal Identifiable Information</strong> (names, email addresses, phone numbers, addresses)</li>
      <li><strong>Usage or Analytics Data</strong> (IP addresses, browser fingerprints, device types, session duration)</li>
      <li><strong>Input Data</strong> (any values you enter in the cups or milliliters fields remain only in your browser memory)</li>
      <li><strong>Location or Tracking Data</strong> of any kind</li>
    </ul>
    <p>All calculations happen locally using JavaScript. Your entered numbers never leave your device.</p>

    <h2>3. How the Converter Operates</h2>
    <p>When you use the tool:</p>
    <ul>
      <li><strong>Input & Processing</strong>: Values are processed in real time using reactive declarations in the browser.</li>
      <li><strong>No Network Requests</strong>: No data is sent to any server — not ours, not third parties.</li>
      <li><strong>No Persistent Storage</strong>: We do not use localStorage, sessionStorage, IndexedDB, or any form of persistent client-side storage for your inputs.</li>
      <li><strong>Temporary Memory Only</strong>: Any value you type exists only in JavaScript variables during your current session and is discarded when you close or refresh the page.</li>
    </ul>

    <h2>4. Third-Party Services & CDNs</h2>
    <p>The site uses Bootstrap via a public CDN for styling and layout. CDNs may log standard request metadata (such as IP address) for their own operational purposes — this is outside our control and not linked to any user activity on the converter. We do not use analytics, advertising, or tracking scripts of any kind.</p>

    <h2>5. Cookies & Tracking Technologies</h2>
    <p>This website <strong>does not use cookies</strong>, tracking pixels, web beacons, or any other technologies designed to monitor or profile users. Every visit is <strong>completely stateless</strong>.</p>

    <h2>6. Data Security</h2>
    <p>Since we collect no data, there is no risk of data breach from our side. We recommend using a modern, up-to-date browser and avoiding entering sensitive information into any web tool (even client-side ones) if you are concerned about local device security.</p>

    <h2>7. Children’s Privacy</h2>
    <p>The converter is not directed to children under 13. We do not knowingly collect data from children.</p>

    <h2>8. International Users & Compliance</h2>
    <p>As no personal data is collected, the tool inherently complies with major privacy regulations including <strong>GDPR</strong>, <strong>CCPA/CPRA</strong>, <strong>POPIA</strong>, and similar laws.</p>

    <h2>9. Changes to This Policy</h2>
    <p>We may update this Privacy Policy occasionally. Any changes will be posted here with a new effective date. Continued use after changes constitutes acceptance.</p>

    <h2>10. Contact</h2>
    <p>For questions about this policy, please reach out via the contact information provided on the site (if any).</p>

    <p class="italic-note">Our <strong>zero-data-collection</strong> approach means your conversions stay private — always. Thank you for trusting us with your measurements.</p>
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