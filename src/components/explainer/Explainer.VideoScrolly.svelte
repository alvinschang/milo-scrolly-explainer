<script>
	/**
	 * Scroll-driven video with floating text boxes.
	 *
	 * Every step owns a slice of the video timeline (`start_time` to `end_time`,
	 * in seconds). Scrolling through that step scrubs the video across its slice,
	 * forward or backward, so the video is never "played" — it is seeked to match
	 * the scroll position.
	 *
	 * <VideoScrolly steps={copy.detention_scrolly} src="assets/foo.mp4" />
	 */
	import { prefersReducedMotion } from "svelte/motion";
	import inView from "$actions/inView.js";
	import Scrolly from "$components/helpers/Scrolly.svelte";

	function parseLinks(text) {
    const parts = [];
    const pattern = /\[([^\]]+)\]\(((?:https?:\/\/|mailto:)[^\s)]+)\)/g;
    let lastIndex = 0;

    for (const match of text.matchAll(pattern)) {
        const index = match.index;

        if (index > lastIndex) {
            parts.push({ text: text.slice(lastIndex, index) });
        }

        parts.push({ text: match[1], href: match[2] });
        lastIndex = index + match[0].length;
    }

    if (lastIndex < text.length) {
        parts.push({ text: text.slice(lastIndex) });
    }

    return parts;
}

	let {
		steps = [],
		src,
		description = "",
		poster = undefined,
		anchor = 0.5,
		smoothing = 0.18
	} = $props();

	let value = $state();
	let video = $state();
	let stepNodes = $state([]);

	// plain variables: the raf loop reads them every frame, nothing renders them
	let ready = false;
	let frame;
	let targetTime = 0;
	let renderedTime = 0;

	const seconds = (v) => {
		const n = parseFloat(v);
		return Number.isFinite(n) ? n : 0;
	};

	// archieml gives one string per step, with blank lines between paragraphs
	const paragraphs = (text) =>
		String(text ?? "")
			.split(/\r?\n\s*\r?\n/)
			.map((d) => d.trim())
			.filter(Boolean);

	function setTarget(i, progress) {
		const step = steps[i];
		if (!step) return;
		const start = seconds(step.start_time);
		const end = seconds(step.end_time);
		targetTime = start + (end - start) * progress;
	}

	// find which step the anchor line is currently crossing, and how far into it.
	// steps sit flush against each other, so progress runs 0 -> 1 across each one
	// and hands off to the next with no gap.
	function measure() {
		const first = stepNodes[0];
		if (!first) return;

		const line = window.innerHeight * anchor;

		if (line < first.getBoundingClientRect().top) return setTarget(0, 0);

		for (let i = 0; i < stepNodes.length; i++) {
			const node = stepNodes[i];
			if (!node) continue;
			const { top, height } = node.getBoundingClientRect();
			const progress = (line - top) / height;
			if (progress >= 0 && progress < 1) return setTarget(i, progress);
		}

		setTarget(steps.length - 1, 1);
	}

	function tick() {
		measure();

		// poll instead of listening for `loadedmetadata`: the video can report
		// metadata before svelte has attached a handler, and that race leaves the
		// scrubber dead for the whole page. the loop is already running, so this
		// costs nothing.
		if (!ready && video?.readyState >= 1 && video.duration > 0) {
			ready = true;
			// start where the scroll already is instead of easing up from 0
			renderedTime = targetTime;
		}

		if (ready) {
			// ease toward the target so a flung scroll doesn't strobe the video
			const ease = prefersReducedMotion.current ? 1 : smoothing;
			const diff = targetTime - renderedTime;
			renderedTime =
				Math.abs(diff) < 0.004 ? targetTime : renderedTime + diff * ease;

			const next = Math.min(Math.max(renderedTime, 0), video.duration);
			// avoid queuing a seek for a frame that is already on screen
			if (Math.abs(video.currentTime - next) > 0.001) video.currentTime = next;
		}

		frame = requestAnimationFrame(tick);
	}

	function start() {
		if (!frame) frame = requestAnimationFrame(tick);
	}

	function stop() {
		if (frame) cancelAnimationFrame(frame);
		frame = undefined;
	}

	$effect(() => stop);
</script>

<section class="video-scrolly" use:inView onenter={start} onexit={stop}>
	<div class="sticky" aria-hidden="true">
		<!-- svelte-ignore a11y_media_has_caption -->
		<video
			bind:this={video}
			{src}
			{poster}
			muted
			playsinline
			preload="auto"
			tabindex="-1"
			disablepictureinpicture
		></video>
	</div>

	<div class="steps">
		{#if description}
			<p class="sr-only">{description}</p>
		{/if}

		<div class="spacer"></div>

		<Scrolly bind:value>
			{#each steps as step, i}
				{@const active = value === i}
				<div class="step {step.addclass}" class:active bind:this={stepNodes[i]}>
					<div class="box">
						{#each paragraphs(step.text) as line}
							<p>
  							  {#each parseLinks(line) as part}
      								{#if part.href}
           								 <a href={part.href}>{part.text}</a>
       								 {:else}
           						 		{part.text}
       						 		{/if}
   						 		{/each}
							</p>
						{/each}
					</div>
				</div>
			{/each}
		</Scrolly>

		<div class="spacer"></div>
	</div>
</section>

<style>
	.video-scrolly {
		position: relative;
	}

	.sticky {
		position: sticky;
		top: 0;
		height: 100vh;
		overflow: hidden;
		background: var(--color-gray-900);
		z-index: var(--z-base);
	}

	video {
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	/* pull the steps back up over the sticky video */
	.steps {
		position: relative;
		margin-top: -100vh;
		z-index: var(--z-top);
	}

	/* half a screen of runway so the first box lands centered on the video's
	   first frame, and the last box gets to finish before the video unsticks */
	.spacer {
		height: 50vh;
	}

	.step {
		height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 0 1rem;
		/* let scroll gestures and clicks fall through to the video underneath */
		pointer-events: none;
	}
	.step.hide { opacity: 0; }
	.step.title .box {    
		color: white; 
		max-width: 28rem;
    	padding: 1.5rem;
    	border-radius: var(--radius-md);
    	background: transparent;
    	box-shadow: none; }
	.box {
		pointer-events: auto;
		width: 100%;
		max-width: 28rem;
		padding: 1.5rem;
		border-radius: var(--radius-md);
		background: var(--color-bg);
		box-shadow: 0 2px 24px rgb(0 0 0 / 0.3);
		opacity: 0.25;
		transition: opacity calc(var(--1s) * 0.4);
	}
	.step.title .box a {
    color: #F15A24;
}

	.step.active .box {
		opacity: 1;
	}

	.box a,
	.box a:visited {
    color: #F15A24;
	text-decoration-color: #F15A24;
	}

	.box p {
		margin: 0;
	}

	.box p + p {
		margin-top: 1em;
	}
</style>
