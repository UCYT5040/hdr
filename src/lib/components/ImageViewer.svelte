<script lang="ts">
	import type { HdrImage } from '#lib/images.js';

	const { image }: { image: HdrImage } = $props();
</script>

<main>
	<div class="stage">
		<img class="hdr" src={image.hdrSrc} alt={image.alt} />
		<img class="sdr" src={image.sdrSrc} alt="" aria-hidden="true" />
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
		clip-path: inset(0 0 50% 0);
		dynamic-range-limit: no-limit;
	}

	img.sdr {
		clip-path: inset(50% 0 0 0);
		dynamic-range-limit: standard;
	}

	.divider {
		position: absolute;
		left: 0;
		right: 0;
		top: 50%;
		border-top: 1px solid rgba(255, 255, 255, 0.45);
		pointer-events: none;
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
