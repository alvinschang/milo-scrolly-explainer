<script>
	import { getContext } from "svelte";
	import Explainer from "$components/explainer/Explainer.svelte";
	const copy = getContext("copy");
	// const data = getContext("data");
</script>

<Explainer />

<svelte:boundary onerror={(e) => console.error(e)}></svelte:boundary>