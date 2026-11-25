<script>
	import { getContext, onMount } from "svelte";
	import { asset } from "$app/paths";
	import VideoScrolly from "$components/explainer/Explainer.VideoScrolly.svelte";

	const copy = getContext("copy");
	let activeSection = $state("detention");
	let sectionProgress = $state({
		detention: 0,
		"due-process": 0,
		afterword: 0
	});

	const tocSections = [
		{ id: "detention", label: "Detention" },
		{ id: "due-process", label: "Due process" },
		{ id: "afterword", label: "Afterword" }
	];

	onMount(() => {
		const sections = document.querySelectorAll(".content-section");
		let progressFrame;
		const updateProgress = () => {
			progressFrame = undefined;
			const nextProgress = {};
			for (const { id } of tocSections) {
				const section = document.getElementById(id);
				if (!section) continue;

				const { top, height } = section.getBoundingClientRect();
				nextProgress[id] = Math.min(
					1,
					Math.max(0, (window.innerHeight - top) / (height + window.innerHeight))
				);
			}
			sectionProgress = nextProgress;
		};
		const scheduleProgressUpdate = () => {
			if (progressFrame === undefined) {
				progressFrame = requestAnimationFrame(updateProgress);
			}
		};

		const observer = new IntersectionObserver(
			(entries) => {
				const visibleSection = entries.find((entry) => entry.isIntersecting);
				if (visibleSection) activeSection = visibleSection.target.id;
			},
			{ rootMargin: "-49% 0px -49% 0px" }
		);

		sections.forEach((section) => observer.observe(section));
		updateProgress();
		window.addEventListener("scroll", scheduleProgressUpdate, { passive: true });
		window.addEventListener("resize", scheduleProgressUpdate);
		return () => {
			observer.disconnect();
			window.removeEventListener("scroll", scheduleProgressUpdate);
			window.removeEventListener("resize", scheduleProgressUpdate);
			if (progressFrame !== undefined) cancelAnimationFrame(progressFrame);
		};
	});
</script>

<article>
	<header class="prose">
		<h1>{copy.headline}</h1>
		<p class="byline">{copy.byline}</p>
	</header>

	<nav
		class="toc"
		class:due-process-active={activeSection === "due-process"}
		aria-label="Table of contents"
	>
		<div class="toc-items">
			{#each tocSections as section}
				<a
					class="toc-item"
					class:active={activeSection === section.id}
					href="#{section.id}"
					aria-current={activeSection === section.id ? "location" : undefined}
					aria-label={`${section.label}, ${Math.round((sectionProgress[section.id] ?? 0) * 100)}% read`}
				>
					<span class="toc-dot" aria-hidden="true"></span>
					<span
						class="progress-track"
						role="progressbar"
						aria-label={`${section.label} reading progress`}
						aria-valuemin="0"
						aria-valuemax="100"
						aria-valuenow={Math.round((sectionProgress[section.id] ?? 0) * 100)}
					>
						<span
							class="progress-fill"
							style={`height: ${(sectionProgress[section.id] ?? 0) * 100}%`}
						></span>
					</span>
					<span class="toc-detail">
						<span>{section.label}</span>
					</span>
				</a>
			{/each}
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

.toc-items {
	display: flex;
	flex-direction: column;
	gap: 0;
}

.toc-item {
	position: relative;
	display: block;
	width: 0.8rem;
	height: 2.5rem;
	color: #F15A24;
	text-decoration-color: currentColor;
}

.toc-dot {
	position: absolute;
	top: 0.1rem;
	left: 0;
	width: 0.8rem;
	height: 0.8rem;
	border: 2px solid currentColor;
	border-radius: 50%;
	transition:
		background-color 160ms ease,
		transform 160ms ease;
}

.toc-detail {
	position: absolute;
	top: 0.1rem;
	left: 100%;
	display: flex;
	flex-direction: column;
	gap: 0.25rem;
	min-width: 9rem;
	padding-left: 0.75rem;
	white-space: nowrap;
	opacity: 0;
	visibility: hidden;
	transform: translate(0.35rem, 0);
	transition:
		opacity 160ms ease,
		transform 160ms ease,
		visibility 160ms;
}

.toc-item:hover .toc-detail,
.toc-item:focus-visible .toc-detail {
	opacity: 1;
	visibility: visible;
	transform: translate(0, 0);
}

.toc-item:hover .toc-dot,
.toc-item:focus-visible .toc-dot,
.toc-item.active .toc-dot {
	background: currentColor;
	transform: scale(1.15);
}

.toc.due-process-active .toc-item {
	color: white;
}

.toc-item.active .toc-detail {
	font-weight: 700;
}

.progress-track {
	position: absolute;
	top: 1rem;
	bottom: 0.1rem;
	left: 0.35rem;
	width: 3px;
	overflow: hidden;
	background: rgb(241 90 36 / 0.25);
}

.progress-fill {
	display: block;
	width: 100%;
	background: #F15A24;
	transition: height 100ms linear;
}

.toc.due-process-active .progress-track {
	background: rgb(255 255 255 / 0.25);
}

.toc.due-process-active .progress-fill {
	background: white;
}

.toc-item:focus-visible {
	outline: 2px solid #F15A24;
	outline-offset: 3px;
}

@media (prefers-reduced-motion: reduce) {
	.toc-dot,
	.toc-detail,
	.progress-fill {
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
