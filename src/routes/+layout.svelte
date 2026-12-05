<script lang="ts">
	import './layout.css';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href="https://cdn.jsdelivr.net/gh/jdecked/twemoji@v17.0.3/assets/svg/26a1.svg" />
</svelte:head>
{@render children()}
