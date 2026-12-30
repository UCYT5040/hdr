<script lang="ts">
	import type { HdrImage } from '#lib/images.js';

	const { image }: { image: HdrImage } = $props();

	let stage: HTMLDivElement | undefined = $state();
	let split: number = $state(50);
	let dragging: boolean = $state(false);

	function updateSplit(clientY: number) {
		if (!stage) return;
		const rect = stage.getBoundingClientRect();
		if (rect.height <= 0) return;
		const pct = ((clientY - rect.top) / rect.height) * 100;
		split = Math.min(100, Math.max(0, pct));
	}

	function handlePointerDown(event: PointerEvent) {
		if (event.pointerType === 'mouse' && event.button !== 0) return;
		stage?.setPointerCapture(event.pointerId);
		dragging = true;
		updateSplit(event.clientY);
	}

	function handlePointerMove(event: PointerEvent) {
		if (!dragging) return;
		updateSplit(event.clientY);
	}

	function handlePointerUp() {
		if (!dragging) return;
		dragging = false;
		split = 50;
	}
</script>

<main>
	<div
		class="stage"
		class:dragging
		style:--split="{split}%"
		bind:this={stage}
		role="slider"
		aria-label="HDR and SDR split position"
		aria-orientation="vertical"
		aria-valuemin={0}
		aria-valuemax={100}
		aria-valuenow={Math.round(split)}
		tabindex="0"
		onpointerdown={handlePointerDown}
		onpointermove={handlePointerMove}
		onpointerup={handlePointerUp}
		onpointercancel={handlePointerUp}
		onlostpointercapture={handlePointerUp}
	>
		<img class="hdr" src={image.hdrSrc} alt={image.alt} draggable="false" />
		<img class="sdr" src={image.sdrSrc} alt="" aria-hidden="true" draggable="false" />
		<div class="divider" aria-hidden="true"></div>
	</div>

	<div class="labels">
		<div class="attribution">
			<span>{image.title}</span>
			<span class="meta">
				Photo by
				<!-- eslint-disable-next-line svelte/no-navigation-without-resolve -->
				<a href={image.sourceUrl} target="_blank" rel="noopener noreferrer">{image.author}</a>
				(<!-- eslint-disable-next-line svelte/no-navigation-without-resolve --><a
					href={image.licenseUrl}
					target="_blank"
					rel="noopener noreferrer">{image.license}</a
				>)
			</span>
		</div>

		<div class="vertical-labels">
			<span>hdr</span>
			<span>&varr;</span>
			<span>sdr</span>
		</div>
	</div>
</main>

<style>
	main {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		width: calc(100% - 2rem);
		flex-grow: 1;
		padding: 1rem;
		gap: 1rem;
		min-height: 0;
	}

	.stage {
		position: relative;
		width: 100%;
		flex-grow: 1;
		min-height: 0;
		cursor: ns-resize;
		touch-action: none;
		user-select: none;
	}

	img {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		object-fit: contain;
		display: block;
		user-select: none;
		pointer-events: none;
	}

	img.hdr {
		clip-path: inset(0 0 calc(100% - var(--split)) 0);
		dynamic-range-limit: no-limit;
	}

	img.sdr {
		clip-path: inset(var(--split) 0 0 0);
		dynamic-range-limit: standard;
	}

	.divider {
		position: absolute;
		left: 0;
		right: 0;
		top: var(--split);
		border-top: 1px solid rgba(255, 255, 255, 0.55);
		pointer-events: none;
		transition: top 0.25s ease-out;
	}

	.divider::after {
		content: '';
		position: absolute;
		left: 50%;
		top: -1px;
		width: 2.5rem;
		height: 0.25rem;
		transform: translate(-50%, -50%);
		border-radius: 999px;
		background-color: rgba(255, 255, 255, 0.85);
	}

	.stage:not(.dragging) img {
		transition: clip-path 0.25s ease-out;
	}

	.stage.dragging .divider {
		transition: none;
	}

	.labels {
		display: flex;
		flex-direction: row;
		justify-content: space-between;
		align-items: end;
		width: 100%;
		gap: 1rem;
	}

	.attribution {
		display: flex;
		flex-direction: column;
		gap: 0.125rem;
	}

	.meta {
		font-size: 0.85rem;
		opacity: 0.8;
	}

	.vertical-labels {
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		align-items: center;
		flex-shrink: 0;
	}
</style>
