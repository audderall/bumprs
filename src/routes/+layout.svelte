<script lang="ts">
	import '../app.css';
	import type { Snippet } from 'svelte';

	let { children }: { children: Snippet } = $props();
</script>

<svelte:head>
	<title>Bumprs - Automated Discord Server Growth</title>
	<meta name="description" content="Automate your Discord server growth with Bumprs. Set it up once and watch your server grow." />
</svelte:head>

{@render children()}
