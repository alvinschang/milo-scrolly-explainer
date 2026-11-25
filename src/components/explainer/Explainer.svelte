<script>
	import { getContext, onMount } from "svelte";
	import { asset } from "$app/paths";
	import VideoScrolly from "$components/explainer/Explainer.VideoScrolly.svelte";

	const copy = getContext("copy");
	let activeSection = $state("detention");

	onMount(() => {
		const sections = document.querySelectorAll(".content-section");
		const observer = new IntersectionObserver(
			(entries) => {
				const visibleSection = entries.find((entry) => entry.isIntersecting);
				if (visibleSection) activeSection = visibleSection.target.id;
			},
			{ rootMargin: "-49% 0px -49% 0px" }
		);

		sections.forEach((section) => observer.observe(section));
		return () => observer.disconnect();
	});
</script>

<article>
	<header class="prose">
		<h1>{copy.headline}</h1>
		<p class="byline">{copy.byline}</p>
	</header>

	<nav class="toc" aria-label="Table of contents">
		<span
			class="toc-icon"
			class:due-process-active={activeSection === "due-process"}
			aria-hidden="true"
		>
			☰
		</span>
		<div class="toc-links">
			<a href="#detention">Detention</a>
			<a href="#due-process">Due process</a>
			<a href="#afterword">Afterword</a>
		</div>
	</nav>

<section id="detention" class="content-section">
    <h2>Detention</h2>
	<VideoScrolly
		steps={copy.detention_scrolly}
		src={asset("/assets/explainer/detention_scrolly.mp4")}
		description="Describe what the detention video shows, for screen readers."
		anchor={0.5}
	/>
</section>

<section id="due-process" class="content-section">
    <h2>Due Process</h2>
	<VideoScrolly
		steps={copy.due_process_scrolly}
		src={asset("/assets/explainer/due_process_scrolly.mp4")}
		description="Describe what the due process video shows, for screen readers."
		anchor={0.5}
	/>
</section>

<section id="afterword" class="content-section">
    <h2>Afterword</h2>
	<div class="prose">
    <p>Various immigration historians, congressmen, and immigrant rights communities have pointed out that as long as there is profit in detention, the incentive to detain more people will continue. 
Private detention companies like Delaney Hall enter contracts with the Department of Homeland Security (DHS) for funding. The company that owns Delaney Hall, GEO Group, <a href="https://www.usaspending.gov/award/CONT_AWD_70CDCR25FR0000029_7012_70CDCR25D00000007_7012">stated</a> they generally use per diem payments, meaning they are paid based on occupancy. In a <a href="https://www.usaspending.gov/award/CONT_AWD_70CDCR25FR0000029_7012_70CDCR25D00000007_7012">2025 contract,</a>DHS promised GEO Group an obligated amount of $58,637,673 of tax payer dollars to fund detention services
</p>
    <p>Immigration writer, <a href="https://www.bostonreview.net/articles/how-not-to-abolish-ice/">Harsha Walia</a>, emphasizes how the larger system of detention does not end with more access to lawyers to separate the “legal” immigrants from the “illegal”, but instead with an end to immigration detention..</p>
</div>
</section>

</article>

<style>
.toc {
	position: fixed;
	top: 50%;
	left: 1rem;
	transform: translateY(-50%);
	z-index: 20;
}

.toc-icon {
	display: grid;
	width: 3rem;
	height: 3rem;
	place-items: center;
	border: 1px solid currentColor;
	border-radius: 50%;
	color: #F15A24;
	font-size: 1.25rem;
	cursor: default;
}

.toc-icon.due-process-active {
	color: white;
}

.toc-links {
	position: absolute;
	top: 50%;
	left: calc(100% + 0.75rem);
	display: flex;
	flex-direction: column;
	gap: 0.75rem;
	white-space: nowrap;
	opacity: 0;
	visibility: hidden;
	transform: translate(0.5rem, -50%);
	transition:
		opacity 160ms ease,
		transform 160ms ease,
		visibility 160ms;
}

.toc:hover .toc-links,
.toc:focus-within .toc-links {
	opacity: 1;
	visibility: visible;
	transform: translate(0, -50%);
}

.toc a {
	color: #F15A24;
	text-decoration: underline;
	text-decoration-color: #F15A24;
}

.toc a:focus-visible {
	outline: 2px solid #F15A24;
	outline-offset: 3px;
}

@media (prefers-reduced-motion: reduce) {
	.toc-links {
		transition: none;
	}
}

.content-section {
    scroll-margin-top: 4rem;
}

	article {
    font-family: Arial, Helvetica, sans-serif;
	}

	.prose {
		max-width: 34rem;
		margin: 0 auto;
		padding: 0rem 0rem;
		color: white;
		min-height: 100vh;
    	display: flex;
   	 	flex-direction: column;
   	 	justify-content: center;
	}

	.prose a,
.prose a:visited {
    color: #F15A24;
    text-decoration: underline;
    text-decoration-color: #F15A24;
}

	.byline {
		font-family: Arial, Helvetica, sans-serif;
		color: var(--color-fg-light);
	}

	figure {
		margin: 2rem 0 0 0;
	}

	figcaption {
		font-family: Arial, Helvetica, sans-serif;
		font-size: var(--14px, 14px);
		color: var(--color-fg-light);
		margin-top: 0.5rem;
	}

	
</style>
