<script>
	export let experience;
</script>

<section class="section">
	<h2>
		<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
			<path d="M16 20V4a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"/>
			<rect width="20" height="14" x="2" y="6" rx="2"/>
		</svg>
		Experience
	</h2>

	{#each experience as job, i}
		<div class="entry animate-in" style="animation-delay: {0.1 * i}s">
			<div class="entry-header">
				<div>
					<h3 class="entry-title">{job.title}</h3>
					<span class="entry-company">
						{job.company}
						{#if job.via}
							<span class="via">(via {job.via})</span>
						{/if}
					</span>
				</div>
				<span class="entry-period">{job.period}</span>
			</div>
			<p class="entry-description">{job.description}</p>
			{#if job.achievements && job.achievements.length > 0}
				<ul class="entry-achievements">
					{#each job.achievements as achievement}
						<li>{achievement}</li>
					{/each}
				</ul>
			{/if}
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
		margin-bottom: 1.5rem;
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
		margin-bottom: 0.5rem;
	}

	.entry-title {
		margin: 0;
		font-size: 1.1rem;
		font-weight: 600;
	}

	.entry-company {
		color: var(--primary-color);
		font-size: 0.95rem;
		font-weight: 600;
	}

	.via {
		color: var(--text-light);
		font-size: 0.9rem;
	}

	.entry-period {
		color: var(--text-light);
		font-size: 0.9rem;
		white-space: nowrap;
	}

	.entry-description {
		color: var(--text-muted);
		font-size: 0.95rem;
		margin: 0.5rem 0;
		line-height: 1.6;
	}

	.entry-achievements {
		margin: 0.75rem 0 0 0;
		padding-left: 1.25rem;
		color: var(--text-muted);
		font-size: 0.9rem;
	}

	.entry-achievements li {
		margin-bottom: 0.25rem;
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
