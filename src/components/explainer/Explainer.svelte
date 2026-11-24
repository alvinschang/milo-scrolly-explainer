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

	<VideoScrolly
		steps={copy.detention_scrolly}
		src={asset("/assets/explainer/detention_scrolly.mp4")}
		description="Describe what the detention video shows, for screen readers."
		anchor={0.5}
	/>

	<VideoScrolly
		steps={copy.due_process_scrolly}
		src={asset("/assets/explainer/due_process_scrolly.mp4")}
		description="Describe what the due process video shows, for screen readers."
		anchor={0.5}
	/>

</article>

<style>
	article {
    font-family: Arial, Helvetica, sans-serif;
	}

	.prose {
		max-width: 34rem;
		margin: 0 auto;
		padding: 0rem 0rem;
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
