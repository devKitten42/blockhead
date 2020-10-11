<script>
	export let value = 0.0
	export let token = 'ETH'
	export let decimals = 3
	
	import TokenIcon from './TokenIcon.svelte';
</script>

<style>
	div {
		display: inline-grid;
		grid-auto-flow: column;
		align-items: center;
		gap: 0.33em;

		align-self: baseline;
	}
</style>

<div>
	<TokenIcon {token} />
	<span>
		{value.toFixed(decimals)}
		{token}
	</span>
</div>