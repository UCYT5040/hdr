<script lang="ts">
	import Button from '#lib/components/Button.svelte';
	import ColorCanvas from '#lib/components/ColorCanvas.svelte';
	import ColorPicker from '#lib/components/ColorPicker.svelte';
	import ImagePicker from '#lib/components/ImagePicker.svelte';
	import ImageViewer from '#lib/components/ImageViewer.svelte';
	import type { HdrImage } from '#lib/images.js';
	import { Palette, Image } from '@lucide/svelte';

	let mode: 'color' | 'image' | undefined = $state();

	let pickerOpen: boolean = $state(false);

	$effect(() => {
		if (pickerOpen) {
			if (mode === undefined) {
				pickerOpen = false;
			} else {
				if (picker && !picker.open) {
					picker.showModal();
				}
			}
		}
	});

	let picker: HTMLDialogElement | undefined = $state();

	let color: string = $state('#000');
	let selectedImage: HdrImage | undefined = $state();
</script>

<div class="app">
	<div class="buttons">
		<Button
			icon={Palette}
			text="Color"
			onclick={() => {
				mode = 'color';
				pickerOpen = true;
			}}
		/>
		<Button
			icon={Image}
			text="Image"
			onclick={() => {
				mode = 'image';
				pickerOpen = true;
			}}
		/>
	</div>

	{#if mode === 'color'}
		<ColorCanvas {color} />
	{:else if mode === 'image'}
		{#if selectedImage}
			<ImageViewer image={selectedImage} />
		{/if}
	{:else}
		<p class="prompt">Please select a mode.</p>
	{/if}
</div>

{#if pickerOpen}
	<dialog class="picker" bind:this={picker} closedby="any" onclose={() => (pickerOpen = false)}>
		{#if mode === 'color'}
			<ColorPicker
				onPick={(newColor) => {
					color = newColor;
					pickerOpen = false;
				}}
			/>
		{:else if mode === 'image'}
			<ImagePicker
				onPick={(image) => {
					selectedImage = image;
					pickerOpen = false;
				}}
			/>
		{/if}
	</dialog>
{/if}

<style>
	.buttons {
		display: flex;
		gap: 1rem;
		flex-wrap: wrap;
		padding: 1rem 1rem 0;
	}

	.app {
		display: flex;
		flex-direction: column;
		width: 100%;
		height: 100%;
	}

	.prompt {
		flex-grow: 1;
		display: flex;
		align-items: center;
		justify-content: center;
		text-align: center;
		font-size: 1.5rem;
		margin: 0;
		padding: 1rem;
	}

	dialog {
		width: 80%;
		height: 80%;
		max-width: 48rem;
		background-color: rgba(0, 0, 0, 0.5);
		border: none;
		overflow: auto;

		opacity: 0;
		transform: scale(0.9);

		transition:
			opacity 0.3s ease,
			transform 0.3s ease,
			display 0.3s allow-discrete,
			overlay 0.3s allow-discrete;
	}

	dialog[open] {
		opacity: 1;
		transform: scale(1);
	}

	@starting-style {
		dialog[open] {
			opacity: 0;
			transform: scale(0.9);
		}
	}

	dialog::backdrop {
		background-color: rgba(0, 0, 0, 0);
		transition:
			background-color 0.3s ease,
			display 0.3s allow-discrete,
			overlay 0.3s allow-discrete;
	}

	dialog[open]::backdrop {
		background-color: rgba(0, 0, 0, 0.5);
	}

	@starting-style {
		dialog[open]::backdrop {
			background-color: rgba(0, 0, 0, 0);
		}
	}
</style>
