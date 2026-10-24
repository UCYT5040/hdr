<script lang="ts">
	let {
		onPick
	}: {
		onPick: (color: string) => void;
	} = $props();

	const saturations = [100, 90, 80, 70, 60, 50, 50, 50, 40, 30];
	const luminosities = [60, 50, 50, 50, 50, 50, 40, 30, 20, 10];
	const hues = [0, 30, 60, 90, 120, 150, 180, 210, 240, 270, 300, 330];

	const finalRowSaturation = 0;
	const finalRowLuminosities: number[] = [];
	const finalRowHue = 0;

	for (let i = 0; i < hues.length; i++) {
		finalRowLuminosities.push(100 - (i * 100) / (hues.length - 1));
	}
</script>

<div class="col">
	{#each saturations as saturation, index (index)}
		<div class="row">
			{#each hues as hue (hue)}
				<button
					style="--swatch-color: hsl({hue}, {saturation}%, {luminosities[index]}%);"
					onclick={() => onPick(`hsl(${hue}, ${saturation}%, ${luminosities[index]}%)`)}
					aria-label="Pick color hsl({hue}, {saturation}%, {luminosities[index]}%)"
				></button>
			{/each}
		</div>
	{/each}
	<div class="row">
		{#each finalRowLuminosities as luminosity, index (index)}
			<button
				style="--swatch-color: hsl({finalRowHue}, {finalRowSaturation}%, {luminosity}%);"
				onclick={() => onPick(`hsl(${finalRowHue}, ${finalRowSaturation}%, ${luminosity}%)`)}
				aria-label="Pick color hsl({finalRowHue}, {finalRowSaturation}%, {luminosity}%)"
			></button>
		{/each}
	</div>
</div>

<style>
	button {
		aspect-ratio: 1 / 1;
		flex-grow: 1;
		background-color: var(--swatch-color, transparent);
		border: none;
		padding: 0;
		margin: 0;
	}

	.row {
		display: flex;
		gap: 0.25rem;
		width: 100%;
	}

	.col {
		gap: 0.25rem;
		display: flex;
		align-items: center;
		justify-content: center;
		width: 100%;
		height: 100%;
		flex-direction: column;
	}
</style>
