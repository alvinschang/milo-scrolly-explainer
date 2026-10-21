<script>
	let {
		title = "Title TK",
		description = "Description TK",
		url = "",
		author = "",
		siteName = "",
		keywords = "",
		preloadFont = []
	} = $props();
</script>

<svelte:head>
	<title>{title}</title>
	<meta name="description" content={description} />
	<meta name="author" content={author} />
	<meta name="news_keywords" content={keywords} />

	<meta property="og:title" content={title} />
	<meta property="og:site_name" content={siteName} />
	<meta property="og:description" content={description} />
	<meta property="og:type" content="article" />
	<meta property="og:locale" content="en_US" />

	<meta name="twitter:card" content="summary_large_image" />
	<meta name="twitter:title" content={title} />
	<meta name="twitter:description" content={description} />

	<meta name="robots" content="max-image-preview:large" />

	<!-- social share images and canonical urls need the site's absolute url -->
	{#if url}
		<meta property="og:url" content={url} />
		<meta property="og:image" content="{url}/assets/social-facebook.jpg" />
		<meta property="og:image:type" content="image/jpeg" />
		<meta property="og:image:width" content="1200" />
		<meta property="og:image:height" content="630" />

		<meta name="twitter:site" content={url} />
		<meta name="twitter:image:src" content="{url}/assets/social-twitter.jpg" />

		<link rel="canonical" href="{url}/" />
	{/if}

	{#each preloadFont as href}
		<link rel="preload" {href} as="font" type="font/woff2" crossorigin />
	{/each}
</svelte:head>
