<script lang="ts">
	import type { Component } from 'svelte';
	import type { LucideProps } from '@lucide/svelte';

	const {
		icon: Icon,
		text
	}: {
		icon: Component<LucideProps>;
		text: string;
	} = $props();
</script>

<button>
	<Icon />
	{text}
</button>
