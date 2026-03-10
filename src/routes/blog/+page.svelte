<script lang="ts">
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  const posts = [
    { href: '/blog/posts/post1', title: 'Introducing the Cups to Milliliters Converter', description: 'Discover this simple, client-side tool that delivers instant, bidirectional conversions between cups and milliliters.' },
    { href: '/blog/posts/post2', title: 'Understanding the Precise Conversion Factor', description: 'Explore why the tool uses the exact US customary standard of 1 cup = 236.58824 ml for reliable results.' },
    { href: '/blog/posts/post3', title: 'Live Bidirectional Conversion: How It Works', description: 'Learn how typing in either field instantly updates the other with smooth, real-time calculations.' },
    { href: '/blog/posts/post4', title: 'Achieving Five-Decimal Precision in Recipes', description: 'See why displaying results to exactly five decimal places matters for fine-tuned culinary measurements.' },
    { href: '/blog/posts/post5', title: 'Handling Invalid Inputs Gracefully', description: 'Understand how the converter deals with non-numeric entries or empty fields automatically.' },
    { href: '/blog/posts/post6', title: 'Common Recipe Scenarios: US vs. Metric', description: 'Practical examples of converting common volumes when following international recipes.' },
    { href: '/blog/posts/post7', title: 'Tips for Accurate Volume Measurements', description: 'Best practices for using the converter effectively, including when to round and how to scale.' }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Insights</title>
  <meta name="description" content="Practical tips and conversion insights for cooking and baking." />
</svelte:head>

<div class="container blog-wrapper py-5">
  <header class="blog-header mb-5" in:fade={{ duration: 800 }}>
    <h1 class="display-4 fw-bold mb-3">AxelBase <span class="accent-text">Insights</span></h1>
    <p class="subtitle mx-auto">
      In-depth guides on using our live converter for high-precision volume measurements. 
      Perfect for home cooks and professional bakers.
    </p>
    <div class="header-line"></div>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card post-card h-100">
          <div class="card-body p-4 d-flex flex-column">
            <div class="post-meta mb-2">Article 0{i + 1}</div>
            <h2 class="post-title">{post.title}</h2>
            <p class="post-description flex-grow-1">{post.description}</p>
            <div class="read-more-wrapper mt-3">
              <span class="read-more">Read Full Story</span>
              <div class="arrow-circle">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 16 16">
                  <path fill-rule="evenodd" d="M1 8a.5.5 0 0 1 .5-.5h11.793l-3.147-3.146a.5.5 0 0 1 .708-.708l4 4a.5.5 0 0 1 0 .708l-4 4a.5.5 0 0 1-.708-.708L13.293 8.5H1.5A.5.5 0 0 1 1 8z"/>
                </svg>
              </div>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  :root {
    --steel-blue: #231A24;
    --soft-bg: rgba(35, 26, 36, 0.03);
    --transition-bubbly: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .blog-wrapper {
    max-width: 1100px;
  }

  .blog-header {
    text-align: center;
  }

  .blog-header h1 {
    color: var(--steel-blue);
    letter-spacing: -1px;
  }

  .accent-text {
    background: linear-gradient(120deg, var(--steel-blue), #4a3b4d);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    opacity: 0.8;
  }

  .subtitle {
    font-size: 1.1rem;
    color: #666;
    max-width: 600px;
    line-height: 1.6;
  }

  .header-line {
    width: 60px;
    height: 4px;
    background: var(--steel-blue);
    margin: 1.5rem auto;
    border-radius: 10px;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 2rem;
  }

  .post-card {
    text-decoration: none;
    border: 1px solid rgba(0,0,0,0.05);
    background: white;
    border-radius: 24px;
    transition: var(--transition-bubbly);
    position: relative;
    overflow: hidden;
  }

  .post-card:hover {
    transform: translateY(-10px) scale(1.02);
    box-shadow: 0 20px 40px rgba(35, 26, 36, 0.12);
    border-color: rgba(35, 26, 36, 0.1);
  }

  .post-meta {
    font-size: 0.75rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 1.5px;
    color: #aaa;
  }

  .post-title {
    font-size: 1.35rem;
    font-weight: 700;
    line-height: 1.3;
    color: var(--steel-blue);
    margin-bottom: 1rem;
  }

  .post-description {
    font-size: 0.95rem;
    color: #6c757d;
    line-height: 1.6;
  }

  .read-more-wrapper {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .read-more {
    font-weight: 700;
    font-size: 0.9rem;
    color: var(--steel-blue);
  }

  .arrow-circle {
    width: 30px;
    height: 30px;
    background: var(--soft-bg);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--steel-blue);
    transition: var(--transition-bubbly);
  }

  .post-card:hover .arrow-circle {
    background: var(--steel-blue);
    color: white;
    transform: translateX(5px);
  }

  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>