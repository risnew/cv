<script>
	import { onMount } from 'svelte';

	export let cvData;

	let html2pdf;

	onMount(async () => {
		const module = await import('html2pdf.js');
		html2pdf = module.default;
	});

	function downloadPDF() {
		const pdfContent = createPDFContent();

		const opt = {
			margin: [12, 15, 12, 15],
			filename: 'William_Risne_CV.pdf',
			image: { type: 'jpeg', quality: 0.98 },
			html2canvas: {
				scale: 6,
				useCORS: true,
				letterRendering: true
			},
			jsPDF: {
				unit: 'mm',
				format: 'a4',
				orientation: 'portrait'
			}
		};

		html2pdf().set(opt).from(pdfContent).save();
	}

	function createPDFContent() {
		const container = document.createElement('div');
		container.style.cssText = `
			font-family: 'Segoe UI', Arial, sans-serif;
			font-size: 10pt;
			line-height: 1.5;
			color: #333;
		`;

		container.innerHTML = `
			<div style="margin-bottom: 16px; padding-bottom: 12px; border-bottom: 2px solid #007acc;">
				<h1 style="font-size: 24pt; margin: 0 0 4px 0; color: #333; font-weight: 600;">${cvData.name}</h1>
				<p style="font-size: 12pt; margin: 0 0 8px 0; color: #555;">${cvData.title}</p>
				<div style="font-size: 9pt; color: #007acc;">
					${cvData.contact.email}
					${cvData.contact.phone ? ` · ${cvData.contact.phone}` : ''}
					${cvData.contact.github ? ` · github.com/${cvData.contact.github}` : ''}
				</div>
			</div>

			<p style="margin: 0 0 16px 0; color: #555; font-size: 10pt; line-height: 1.6;">${cvData.summary}</p>

			<div style="margin-bottom: 16px;">
				<h2 style="font-size: 13pt; color: #007acc; border-bottom: 2px solid #e0e0e0; padding-bottom: 4px; margin: 0 0 10px 0; font-weight: 600;">Skills</h2>
				<div style="display: flex; flex-wrap: wrap; gap: 6px;">
					${cvData.skills.map(s => `
						<span style="background: #e6f0ff; color: #003366; padding: 4px 12px; border-radius: 15px; font-size: 9pt; font-weight: 500;">${s.name}</span>
					`).join('')}
				</div>
			</div>

			<div style="margin-bottom: 16px;">
				<h2 style="font-size: 13pt; color: #007acc; border-bottom: 2px solid #e0e0e0; padding-bottom: 4px; margin: 0 0 10px 0; font-weight: 600;">Experience</h2>
				${cvData.experience.map(job => `
					<div style="margin-bottom: 14px; padding-left: 12px; border-left: 3px solid #007acc;">
						<div style="display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 2px;">
							<strong style="font-size: 11pt; color: #333;">${job.title}</strong>
							<span style="font-size: 9pt; color: #777;">${job.period}</span>
						</div>
						<p style="margin: 0 0 6px 0; font-size: 10pt; color: #007acc; font-weight: 600;">
							${job.company}${job.via ? ` <span style="color: #777; font-weight: 400;">(via ${job.via})</span>` : ''}
						</p>
						<p style="margin: 0; font-size: 9.5pt; color: #555; line-height: 1.5;">${job.description}</p>
						${job.achievements && job.achievements.length > 0 ? `
							<ul style="margin: 6px 0 0 0; padding-left: 18px; font-size: 9pt; color: #555;">
								${job.achievements.map(a => `<li style="margin-bottom: 2px;">${a}</li>`).join('')}
							</ul>
						` : ''}
					</div>
				`).join('')}
			</div>

			<div>
				<h2 style="font-size: 13pt; color: #007acc; border-bottom: 2px solid #e0e0e0; padding-bottom: 4px; margin: 0 0 10px 0; font-weight: 600;">Education</h2>
				${cvData.education.map(edu => `
					<div style="margin-bottom: 10px; padding-left: 12px; border-left: 3px solid #007acc;">
						<div style="display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 2px;">
							<strong style="font-size: 10.5pt; color: #333;">${edu.degree}</strong>
							<span style="font-size: 9pt; color: #777;">${edu.period}</span>
						</div>
						${edu.field ? `<p style="margin: 0; font-size: 9pt; font-style: italic; color: #555;">${edu.field}</p>` : ''}
						<p style="margin: 0; font-size: 9.5pt; color: #555;">${edu.institution}</p>
					</div>
				`).join('')}
			</div>
		`;

		return container;
	}
</script>

<button class="btn download-btn" on:click={downloadPDF}>
	<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
		<path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
		<polyline points="7 10 12 15 17 10"/>
		<line x1="12" x2="12" y1="15" y2="3"/>
	</svg>
	Download CV
</button>

<style>
	.download-btn {
		background: var(--primary-color);
		color: white;
		border: none;
		border-radius: 6px;
		padding: 0.75rem 1.25rem;
		cursor: pointer;
		font-size: 0.95rem;
		font-weight: 500;
		transition: background 0.2s ease, transform 0.2s ease;
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		margin-top: 1rem;
	}

	.download-btn:hover {
		background: var(--primary-hover);
		transform: translateY(-1px);
	}

	.download-btn:active {
		transform: translateY(0);
	}

	@media (max-width: 600px) {
		.download-btn {
			width: 100%;
			justify-content: center;
		}
	}

	@media print {
		.download-btn {
			display: none;
		}
	}
</style>
