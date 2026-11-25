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

	<div class="prose">
    <p>Various immigration historians, congressmen, and immigrant rights communities have pointed out that as long as there is profit in detention, the incentive to detain more people will continue. 
Private detention companies like Delaney Hall enter contracts with the Department of Homeland Security (DHS) for funding. The company that owns Delaney Hall, GEO Group, <a href="https://www.usaspending.gov/award/CONT_AWD_70CDCR25FR0000029_7012_70CDCR25D00000007_7012">stated</a> they generally use per diem payments, meaning they are paid based on occupancy. In a <a href="https://www.usaspending.gov/award/CONT_AWD_70CDCR25FR0000029_7012_70CDCR25D00000007_7012">2025 contract,</a>DHS promised GEO Group an obligated amount of $58,637,673 of tax payer dollars to fund detention services
</p>
    <p>Immigration writer, <a href="https://www.bostonreview.net/articles/how-not-to-abolish-ice/">Harsha Walia</a>, emphasizes how the larger system of detention does not end with more access to lawyers to separate the “legal” immigrants from the “illegal”, but instead with an end to immigration detention..</p>
</div>

</article>

<style>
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

