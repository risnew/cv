<script>
	export let education;
</script>

<section class="section">
	<h2>
		<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
			<path d="M22 10v6M2 10l10-5 10 5-10 5z"/>
			<path d="M6 12v5c3 3 9 3 12 0v-5"/>
		</svg>
		Education
	</h2>

	{#each education as edu, i}
		<div class="entry animate-in" style="animation-delay: {0.1 * i}s">
			<div class="entry-header">
				<div>
					<h3 class="entry-title">{edu.degree}</h3>
					{#if edu.field}
						<span class="entry-field">{edu.field}</span>
					{/if}
					<span class="entry-institution">{edu.institution}</span>
				</div>
				<span class="entry-period">{edu.period}</span>
			</div>
		</div>
	{/each}
</section>

<style>
	.section {
		margin-bottom: 1.5rem;
	}

	h2 {
		color: var(--primary-color);
		border-bottom: 2px solid var(--border-color);
		padding-bottom: 0.5rem;
		margin: 2rem 0 1rem 0;
		font-size: 1.4rem;
		font-weight: 600;
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.entry {
		margin-bottom: 1.25rem;
		padding-left: 1rem;
		border-left: 3px solid var(--primary-color);
		animation: fadeInUp 0.5s ease forwards;
		opacity: 0;
	}

	.entry-header {
		display: flex;
		justify-content: space-between;
		align-items: flex-start;
		flex-wrap: wrap;
		gap: 0.5rem;
	}

	.entry-title {
		margin: 0;
		font-size: 1.05rem;
		font-weight: 600;
	}

	.entry-field {
		display: block;
		color: var(--text-muted);
		font-size: 0.9rem;
		font-style: italic;
	}

	.entry-institution {
		display: block;
		color: var(--text-muted);
		font-size: 0.95rem;
	}

	.entry-period {
		color: var(--text-light);
		font-size: 0.9rem;
		white-space: nowrap;
	}

	@keyframes fadeInUp {
		from {
			opacity: 0;
			transform: translateY(15px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@media (max-width: 600px) {
		.entry-header {
			flex-direction: column;
		}
	}

	@media print {
		.entry {
			break-inside: avoid;
		}
	}
</style>
