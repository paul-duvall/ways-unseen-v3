<script setup lang="ts">
useSeoMeta({
	title: "Commissions Terms & Conditions",
	description: "Read the terms and conditions for Ways Unseen illustration commissions, including payment, revisions, rights, and attribution.",
})
</script>

<template>
	<div class="container">
		<article class="terms">
			<h1>Commissions Terms &amp; Conditions</h1>

			<section>
				<h2>1. Payment &amp; Delivery</h2>
				<ul>
					<li>All fees will be invoiced to the Client via email. Invoice(s) will state deadline(s) for payment.</li>
					<li>Scope of work will be agreed prior to first invoice. Where needed, this might include mock-ups and sketches so that both Client and Illustrator are comfortable they understand the agreed details of the final illustration.</li>
					<li>First invoice will be a deposit of 25% of the full amount agreed. Work on final illustration will begin after payment of first invoice.</li>
					<li>The outstanding balance will be invoiced and due upon provision of a watermarked proof image of the final illustration for the Client to accept.</li>
					<li>On receipt of full payment, the Illustrator will deliver all digital files necessary to the Client.</li>
					<li>A timeframe will be agreed prior to first payment and be dependent upon both Illustrator and Client. This will be reliant upon prompt responses to queries and delayed replies may impact final delivery date.</li>
					<li>In the event of the Client not responding to attempted communications, after three failed attempts the project will be considered cancelled.</li>
				</ul>
			</section>

			<section>
				<h2>2. Revisions &amp; Alterations</h2>
				<ul>
					<li>Artist will check-in with the Client as many times as necessary prior to the start of the final illustration to fully understand the brief.</li>
					<li>The Client may request revisions to the mock-up image, where one has been provided.</li>
					<li>Where possible, small alterations can be made to the final illustration if key details need adjusting.</li>
					<li>Additional revisions beyond those minor alterations (where possible) will be billed at 25% of the original commission fee.</li>
				</ul>
			</section>

			<section>
				<h2>3. Rights Granted</h2>
				<ul>
					<li>Rights granted are conditional upon receipt of full payment.</li>
					<li>If Commercial Use rights granted, this enables the Client to use the Illustration in commercial contexts. The Client cannot license the Work to other entities.</li>
					<li>The Client cannot create, sell, or distribute the Illustration as Non-Fungible Tokens (NFT) or any other type of blockchain reliant crypto-art.</li>
					<li>The Client cannot use the illustration to inform any AI-generated images, nor use AI to adjust the image in any way.</li>
					<li>The Artist retains the rights to display all Work created for the commission, including preliminary materials and final art, in their portfolios (and social media), at any point throughout commission process or afterwards, unless otherwise agreed.</li>
				</ul>
			</section>

			<section>
				<h2>4. Attribution</h2>
				<ul>
					<li>To credit the Illustrator under the terms agreed, the Client shall refer to the Illustrator as: “Ways Unseen”</li>
					<li>In contexts where a link to the Illustrator’s work is appropriate, the Client shall link to: “<a href="https://ways-unseen.com">https://ways-unseen.com</a>”</li>
					<li>The pronouns he/him/his will be used when making reference to the Illustrator in any medium.</li>
				</ul>
			</section>

			<section>
				<h2>5. Unauthorised Use</h2>
				<ul>
					<li>The Client will indemnify the Artist against all claims and expenses, including reasonable attorney’s fees, arising from uses for which no release was requested in writing or for uses exceeding the authority granted by a release.</li>
				</ul>
			</section>

			<section>
				<h2>6. Acceptance of Terms</h2>
				<ul>
					<li>The payment of the first invoice by the Client shall evidence acceptance of these terms by the Client.</li>
					<li>Receipt of payment by the Illustrator shall evidence acceptance of these terms by the Illustrator.</li>
				</ul>
			</section>

			<p class="back-link"><NuxtLink to="/Commissions">Back to Commissions</NuxtLink></p>
		</article>
	</div>
</template>

<style scoped>
.container {
	background-color: var(--primary-color-dark);
	padding: 2rem;
}

@media (max-width: 768px) {
	.container {
		padding: 1rem;
	}
}

.terms {
	margin: 0 auto 2rem;
	max-width: 45rem;
}

h1 {
	color: var(--secondary-color);
	font-size: 1.5rem;
	text-align: center;
}

h2 {
	margin-top: 2rem;
	font-size: 1.15rem;
	color: var(--primary-color-lightest);
}

ul {
	padding-left: 1.5rem;
}

li {
	margin-bottom: 0.75rem;
	padding-left: 0.25rem;
}

.back-link {
	margin-top: 2rem;
	text-align: center;
}
</style>
