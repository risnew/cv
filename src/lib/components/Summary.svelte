<script>
	export let summary;
</script>

<p class="summary">{summary}</p>

<style>
	.summary {
		font-size: 1.05rem;
		color: var(--text-muted);
		line-height: 1.7;
		margin: 0 0 1.5rem 0;
	}

	@media (max-width: 600px) {
		.summary {
			text-align: center;
			font-size: 1rem;
		}
	}
</style>
