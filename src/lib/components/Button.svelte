<script lang="ts">
	import type { Component } from 'svelte';
	import type { LucideProps } from '@lucide/svelte';

	const {
		icon: Icon,
		text,
		onclick
	}: {
		icon: Component<LucideProps>;
		text: string;
		onclick?: () => void;
	} = $props();

	const accents = ['#1e90ff', '#ff6347', '#32cd32', '#ff69b4', '#ffa500'];

	let accent: string = $state(accents[Math.floor(Math.random() * accents.length)]);

	function setAccent() {
		accent = accents[Math.floor(Math.random() * accents.length)];
	}

	function handleClick() {
		setAccent();
		if (onclick) {
			onclick();
		}
	}
</script>

<button style:--color-accent={accent} onclick={handleClick}>
	<Icon />
	<span class="button-text">{text}</span>
</button>

<style>
	.button-text {
		display: none; /* Hidden on mobile */
	}

	@media (min-width: 32rem) {
		.button-text {
			display: inline;
		}

		button {
			aspect-ratio: unset;
		}
	}

	button {
		background-color: transparent;
		color: inherit;
		border: 2px solid currentColor;
		border-radius: 0.5rem;
		aspect-ratio: 1 / 1;
		height: 2.5rem;
		display: flex;
		justify-content: center;
		align-items: center;
		flex-grow: 1;
		gap: 0.5rem;
		transition: all 0.2s ease;
	}

	button:hover {
		flex-grow: 1.5;
		border-radius: 0.75rem;
		aspect-ratio: unset;
	}

	button:active {
		color: var(--color-accent, #1e90ff);
		border-color: var(--color-accent, #1e90ff);
	}
</style>
