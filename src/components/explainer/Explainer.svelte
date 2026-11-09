<script>
	import { getContext } from "svelte";
	import { asset } from "$app/paths";
	import VideoScrolly from "$components/explainer/Explainer.VideoScrolly.svelte";

	const copy = getContext("copy");
</script>

<article>
	<header class="prose">
		<h1>{copy.headline}</h1>
		<p class="byline">{copy.byline}</p>
	</header>

	<div class="prose">
		<p>
			Text before the first scrolly goes here. Add as many paragraphs, images,
			or other components as you want.
		</p>
		<p>
			Text before the first scrolly goes here. Add as many paragraphs, images,
			or other components as you want.
		</p>
		<figure>
			<img src={asset("/assets/demo/test.jpg")} alt="A placeholder" />
			<figcaption>A caption for the image above.</figcaption>
		</figure>
	</div>

	<VideoScrolly
		steps={copy.detention_scrolly}
		src={asset("/assets/explainer/detention_scrolly.mp4")}
		description="Describe what the detention video shows, for screen readers."
		anchor={0.5}
	/>

	<div class="prose">
		<p>
			Text between the two scrollies. Anything you put here scrolls normally
			again, so it is a good place to break up the two sequences.
		</p>
		<p>Text after the second scrolly.</p>
		<figure>
			<img src={asset("/assets/demo/test.jpg")} alt="A placeholder" />
			<figcaption>A caption for the image above.</figcaption>
		</figure>
		<p>Text after the second scrolly.</p>
	</div>

	<VideoScrolly
		steps={copy.due_process_scrolly}
		src={asset("/assets/explainer/due_process_scrolly.mp4")}
		description="Describe what the due process video shows, for screen readers."
		anchor={1}
	/>

	<div class="prose">
		<p>Text after the second scrolly.</p>
		<p>Text after the second scrolly.</p>
		<figure>
			<img src={asset("/assets/demo/test.jpg")} alt="A placeholder" />
			<figcaption>A caption for the image above.</figcaption>
		</figure>
		<p>Text after the second scrolly.</p>
		<p>Text after the second scrolly.</p>
	</div>
</article>

<style>
	.prose {
		max-width: 34rem;
		margin: 0 auto;
		padding: 4rem 1rem;
	}

	.byline {
		font-family: var(--font-sans);
		color: var(--color-fg-light);
	}

	figure {
		margin: 2rem 0 0 0;
	}

	figcaption {
		font-family: var(--font-sans);
		font-size: var(--14px, 14px);
		color: var(--color-fg-light);
		margin-top: 0.5rem;
	}
</style>
