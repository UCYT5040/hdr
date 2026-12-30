<script lang="ts">
	import { hdrImages, type HdrImage } from '#lib/images.js';

	let {
		onPick
	}: {
		onPick: (image: HdrImage) => void;
	} = $props();
</script>

<div class="grid">
	{#each hdrImages as image (image.id)}
		<button class="tile" onclick={() => onPick(image)}>
			<img src={image.sdrSrc} alt={image.alt} loading="lazy" />
			<span class="title">{image.title}</span>
		</button>
	{/each}
</div>

<style>
	.grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(12rem, 1fr));
		gap: 0.75rem;
		width: 100%;
		align-content: center;
	}

	.tile {
		display: flex;
		flex-direction: column;
		gap: 0.375rem;
		padding: 0;
		margin: 0;
		border: 2px solid transparent;
		border-radius: 0.5rem;
		background-color: transparent;
		color: #f0f0f0;
		cursor: pointer;
		overflow: hidden;
		text-align: left;
		transition: border-color 0.2s ease;
	}

	.tile:hover,
	.tile:focus-visible {
		border-color: #1e90ff;
	}

	img {
		width: 100%;
		aspect-ratio: 4 / 3;
		object-fit: cover;
		display: block;
		border-radius: 0.375rem;
		dynamic-range-limit: standard;
	}

	.title {
		font-size: 0.9rem;
		padding: 0 0.125rem 0.25rem;
	}
</style>
