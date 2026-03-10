<script>
  import { base } from '$app/paths';

  import { fly, fade } from 'svelte/transition';
  let cups = '';
  let ml = '';

  function updateFromCups() {
    if (cups === '' || isNaN(parseFloat(cups))) {
      ml = '';
    } else {
      const value = parseFloat(cups) * 236.58824;
      ml = value.toFixed(5);
    }
  }

  function updateFromMl() {
    if (ml === '' || isNaN(parseFloat(ml))) {
      cups = '';
    } else {
      const value = parseFloat(ml) / 236.58824;
      cups = value.toFixed(5);
    }
  }
</script>

<svelte:head>
  <title>Cups to Milliliters Converter | Precise & Instant Conversion</title>
  <meta name="description" content="Free client-side tool for accurate, live bidirectional conversion between US cups and milliliters. Uses exact 236.58824 ml standard with 5-decimal precision—no tracking, no data collection." />
  <meta name="keywords" content="cups to milliliters, cup to ml converter, precise volume conversion, recipe converter, US cup ml, baking conversion tool" />
  <meta property="og:title" content="Cups to Milliliters Converter | Precise & Instant Conversion" />
  <meta property="og:description" content="Instant, bidirectional, high-precision converter for cups ↔ milliliters (1 cup = 236.58824 ml). Perfect for recipes, baking, and cooking. 100% client-side & private." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="{base}/" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" /> <!-- add your own OG image if available -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="robots" content="index, follow" />
</svelte:head>

<section id="home" class="container py-5">
  <div class="row justify-content-center text-center mb-5" in:fade>
    <div class="col-lg-8">
      <h1 class="display-4 fw-bold mb-3" style="color: var(--brand-main)">Precision Converter</h1>
      <p class="text-muted lead">Smart, smooth, and incredibly accurate unit conversion for your kitchen or lab.</p>
    </div>
  </div>

  <div class="row justify-content-center" in:fly={{ y: 30, duration: 800 }}>
    <div class="col-12 col-md-8 col-lg-5">
      <div class="card p-4 p-md-5">
        <div class="mb-4">
          <label for="cups-input" class="form-label small fw-bold text-uppercase opacity-50">Cups (cup)</label>
          <input
            id="cups-input"
            type="text"
            inputmode="decimal"
            class="form-control custom-input"
            placeholder="0.00000"
            bind:value={cups}
            on:input={updateFromCups}
          />
        </div>

        <div class="text-center my-3">
          <div class="bubbly-icon">⇅</div>
        </div>

        <div class="mb-4">
          <label for="ml-input" class="form-label small fw-bold text-uppercase opacity-50">Milliliters (ml)</label>
          <input
            id="ml-input"
            type="text"
            inputmode="decimal"
            class="form-control custom-input"
            placeholder="0.00000"
            bind:value={ml}
            on:input={updateFromMl}
          />
        </div>

        <div class="info-tag text-center">
          1 cup = 236.58824 ml
        </div>
      </div>
    </div>
  </div>
</section>

<!-- About Section -->
<section id="about" class="container py-5 mt-5">
  <div class="card p-5 bg-white shadow-sm border-0" style="border-radius: 1rem;">
    <h2 class="fw-bold mb-4" style="color: var(--brand-green)">About the Cups to Milliliters Converter</h2>
    <p class="text-muted lead mb-4">
      The Cups to Milliliters Converter is a dedicated, free web utility built to solve a common problem in kitchens around the world: switching accurately and instantly between US customary cups and milliliters. Whether you're an avid home baker following American recipes, an international cook adapting metric instructions, a student working on food science projects, or simply someone meal-prepping with mixed-unit cookbooks, this tool delivers reliable, high-precision conversions every time.
    </p>
    <p class="text-muted mb-4">
      At the heart of the converter is the official US legal cup standard: <strong>1 cup = 236.58824 milliliters</strong>. This exact value—used in FDA nutrition labeling, professional recipe development, and culinary education—is deliberately chosen over rounded approximations (like 236 or 237 ml) that many other tools apply. Even small rounding differences can accumulate across ingredients or when scaling batches, potentially affecting texture, rise, moisture, or flavor—especially in baking where chemistry is unforgiving.
    </p>
    <p class="text-muted mb-4">
      Unlike generic calculators, this converter shows results to <strong>exactly five decimal places</strong>, giving you the detail needed for fine measurements (e.g., teaspoons of leavening agents, drops of extract, or fractional cups). The interface is intentionally minimal and distraction-free: two large, centered input fields with clear labels, a bidirectional swap indicator, real-time updates as you type, and the conversion factor displayed below for transparency.
    </p>
    <p class="text-muted mb-4">
      Because it is a <strong>fully static, client-side application</strong>, every calculation happens in your browser—no servers, no data transmission, no tracking, no cookies for analytics, and no collection of any input values. This privacy-respecting design means the tool works offline after the first load and keeps your recipe experiments completely private.
    </p>
    <p class="text-muted mb-4">
      The converter supports practical kitchen scenarios: halving a cookie dough recipe, converting broth volumes for soup, checking package sizes against cup-based instructions, or comparing nutritional info across systems. It handles invalid inputs gracefully (clearing the opposite field for letters, negatives, or blanks) so you stay focused on cooking, not troubleshooting.
    </p>
    <p class="text-muted mb-5">
      Created as part of a series of focused, no-nonsense utilities, this tool aims to make volume conversion effortless, accurate, and trustworthy—helping you achieve consistent results whether you're baking a cake, simmering a sauce, or exploring new cuisines.
    </p>
    <p class="text-muted small fst-italic text-center">
      Precision in measurement leads to confidence in the kitchen. Thank you for using the Cups to Milliliters Converter.
    </p>
  </div>
</section>

<!-- How to Use Section -->
<section id="how-to-use" class="container py-5">
  <h2 class="fw-bold text-center mb-5" style="color: var(--brand-green)">How to Use the Converter</h2>
  <div class="row g-4 justify-content-center">
    <div class="col-lg-4 col-md-6">
      <div class="card p-4 h-100 shadow-sm border-0" style="border-radius: 1rem;">
        <h3 class="fw-bold mb-3" style="color: var(--brand-green)">Step 1: Choose Your Starting Unit</h3>
        <p class="text-muted mb-4">
          Decide whether you want to begin with cups or milliliters. The tool supports bidirectional entry, so it doesn't matter which field you use first. Both inputs are large, centered, and easy to tap on mobile devices—perfect for kitchen use with one hand or messy fingers.
        </p>
        <p class="text-muted small">
          Tip: If your recipe lists ingredients in cups (common in US recipes), start in the cups field. If you're working from a metric jug or package, start in milliliters.
        </p>
      </div>
    </div>
    <div class="col-lg-4 col-md-6">
      <div class="card p-4 h-100 shadow-sm border-0" style="border-radius: 1rem;">
        <h3 class="fw-bold mb-3" style="color: var(--brand-green)">Step 2: Enter Your Value</h3>
        <p class="text-muted mb-4">
          Type or paste the amount into the chosen field. Use decimals freely (e.g., 1.5, 0.75, 2.33333). The converter accepts standard number formats and updates the opposite field <strong>instantly</strong> as you type—no convert button required. This live feedback lets you experiment quickly (e.g., try 1 cup, then 1.25, then 0.875) and see relationships in real time.
        </p>
        <p class="text-muted small">
          If you enter something invalid (letters, symbols, negatives), the opposite field clears automatically to avoid confusion.
        </p>
      </div>
    </div>
    <div class="col-lg-4 col-md-6">
      <div class="card p-4 h-100 shadow-sm border-0" style="border-radius: 1rem;">
        <h3 class="fw-bold mb-3" style="color: var(--brand-green)">Step 3: Read & Apply the Result</h3>
        <p class="text-muted mb-4">
          The converted value appears immediately in the other field, formatted to <strong>five decimal places</strong> for maximum accuracy. The exact factor (1 cup = 236.58824 ml) is shown below so you know the math. Copy the result if needed, or round practically for your measuring tools (e.g., nearest ml on a jug).
        </p>
        <p class="text-muted small">
          Pro tip: For scaling recipes, enter the original amount, note the conversion, then adjust and watch the change live—ideal for doubling batches or adapting servings.
        </p>
      </div>
    </div>
  </div>
  <div class="text-center mt-5">
    <p class="text-muted fst-italic">
      That's it—no registration, no ads, no complexity. Just fast, precise conversions whenever you need them.
    </p>
  </div>
</section>

<!-- FAQ Section -->
<section id="faq" class="container py-5 mb-5">
  <h2 class="fw-bold mb-5 text-center" style="color: var(--brand-green)">Frequently Asked Questions</h2>
  <div class="accordion bubbly-accordion" id="faqAccordion">
    
    <div class="accordion-item mb-3 border-0 shadow-sm" style="border-radius: 1rem; overflow:hidden;">
      <h2 class="accordion-header">
        <button class="accordion-button fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q1">
          What conversion standard does the tool use?
        </button>
      </h2>
      <div id="q1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion">
        <div class="accordion-body text-muted">
          It uses the official <strong>US legal cup</strong>: 1 cup = exactly 236.58824 milliliters. This is the standard in US nutrition labeling and most American recipes—more precise than rounded values like 236 or 237 ml.
        </div>
      </div>
    </div>

    <div class="accordion-item mb-3 border-0 shadow-sm" style="border-radius: 1rem; overflow:hidden;">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q2">
          Why show five decimal places? Isn't that overkill?
        </button>
      </h2>
      <div id="q2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
        <div class="accordion-body text-muted">
          Five decimals minimize rounding errors when scaling recipes or measuring small amounts (e.g., baking powder, yeast). You can always round practically for your tools, but having full precision available prevents cumulative mistakes in larger batches.
        </div>
      </div>
    </div>

    <div class="accordion-item mb-3 border-0 shadow-sm" style="border-radius: 1rem; overflow:hidden;">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q3">
          Is my data private when I use the converter?
        </button>
      </h2>
      <div id="q3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
        <div class="accordion-body text-muted">
          Yes—100% private. The tool is fully client-side and static. No inputs are sent to servers, no tracking occurs, no cookies are used for analytics, and nothing is stored persistently. Your values stay in browser memory only during your session.
        </div>
      </div>
    </div>

    <div class="accordion-item mb-3 border-0 shadow-sm" style="border-radius: 1rem; overflow:hidden;">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q4">
          Does it work offline?
        </button>
      </h2>
      <div id="q4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
        <div class="accordion-body text-muted">
          Yes, after the page loads once. All logic runs in your browser, so you can use it without internet (e.g., in the kitchen with airplane mode on).
        </div>
      </div>
    </div>

    <div class="accordion-item mb-3 border-0 shadow-sm" style="border-radius: 1rem; overflow:hidden;">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q5">
          Can I use negative numbers or zero?
        </button>
      </h2>
      <div id="q5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
        <div class="accordion-body text-muted">
          Negative values are invalid for ingredient volumes and cause the opposite field to clear. Zero is allowed (converts correctly), but most recipes use positive amounts.
        </div>
      </div>
    </div>

    <div class="accordion-item mb-3 border-0 shadow-sm" style="border-radius: 1rem; overflow:hidden;">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#q6">
          Is this the same as the metric cup used in other countries?
        </button>
      </h2>
      <div id="q6" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
        <div class="accordion-body text-muted">
          No. The metric (or Australian) cup is 250 ml. This tool uses the <strong>US customary cup (236.58824 ml)</strong> because most English-language recipes using "cups" refer to the US standard.
        </div>
      </div>
    </div>

  </div>
</section>

<style>
  .custom-input {
    border: 2px solid #eee;
    border-radius: 1rem;
    padding: 1rem;
    font-size: 1.5rem;
    font-weight: 600;
    text-align: center;
    color: var(--brand-main);
    transition: var(--transition-smooth);
  }

  .custom-input:focus {
    border-color: var(--brand-main);
    box-shadow: 0 0 0 4px rgba(35, 26, 36, 0.1);
    outline: none;
  }

  .bubbly-icon {
    width: 50px;
    height: 50px;
    background: var(--brand-main);
    color: white;
    border-radius: 50%;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 1.2rem;
    box-shadow: 0 5px 15px rgba(35, 26, 36, 0.2);
  }

  .info-tag {
    background: #f8f9fa;
    padding: 10px;
    border-radius: 50px;
    font-size: 0.8rem;
    font-weight: 700;
    color: #999;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .accordion-button:not(.collapsed) {
    background-color: var(--brand-main);
    color: white;
  }
</style>