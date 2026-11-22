<script setup lang="ts">
import { nextTick, onUnmounted, ref } from "vue"
import printsData from "~/data/prints.json"

interface Print {
	id: string
	title: string
	blurb: string
	size?: "A4" | "A5"
}

const prints = printsData as Print[]
const showImageModal = ref(false)
const selectedPrint = ref<Print | null>(null)
let previousActiveElement: HTMLElement | null = null

function openPrint(print: Print) {
	previousActiveElement = typeof document !== "undefined" ? document.activeElement as HTMLElement | null : null
	selectedPrint.value = print
	showImageModal.value = true
}

function closePrint() {
	showImageModal.value = false
	nextTick(() => previousActiveElement?.focus())
}

onUnmounted(() => {
	previousActiveElement = null
	showImageModal.value = false
})

useSeoMeta({
	title: "Prints",
	description: "Prints from Ways Unseen.",
})
</script>

<template>
	<div class="container">
		<section>
			<div class="title-header">
				<h1>Prints</h1>
				<NuxtLink
					to="/creations"
					class="back-button"
				>
					← Back to Creations
				</NuxtLink>
			</div>
			<p class="intro">
				I have a range of A4 and A5-sized prints available for purchase within the UK, all featuring hand-drawn illustrations. All prints are printed on 140gsm recycled paper.
			</p>
			<p class="intro">
				They can be ordered via the <NuxtLink to="/uk-orders">UK sales form</NuxtLink> along with my other products.
			</p>

			<div class="prints-grid">
				<article
					v-for="print in prints"
					:key="print.id"
					class="print-card"
					role="button"
					tabindex="0"
					:aria-label="`View ${print.title} larger`"
					@click="openPrint(print)"
					@keydown.enter="openPrint(print)"
					@keydown.space.prevent="openPrint(print)"
				>
					<div class="print-image-frame">
						<img
							:src="`/images/prints/${print.id}-2.jpg`"
							:alt="print.title"
							class="print-image"
						>
					</div>
					<div class="print-content">
						<h2>{{ print.title }}</h2>
						<p>{{ print.blurb }}</p>
						<p
							v-if="print.size === 'A4' || print.size === 'A5'"
							class="print-size"
						>
							{{ print.size === "A4" ? "A4 (210mm x 297mm)" : "A5 (148mm x 210mm)" }}
						</p>
					</div>
				</article>
			</div>
			<Transition
				name="print-modal"
				appear
			>
				<AppPrintImageModal
					v-if="showImageModal && selectedPrint"
					:image-sources="[
						`/images/prints/${selectedPrint.id}-1.jpg`,
						`/images/prints/${selectedPrint.id}-2.jpg`,
					]"
					:title="selectedPrint.title"
					@close="closePrint"
				>
					<p>{{ selectedPrint.blurb }}</p>
					<p
						v-if="selectedPrint.size"
						class="print-size"
					>
						{{ selectedPrint.size === "A4" ? "A4 (210mm x 297mm)" : "A5 (148mm x 210mm)" }}
					</p>
					<NuxtLink
						:to="{ path: '/uk-orders', query: { printId: selectedPrint.id } }"
						class="order-print-button"
					>
						Order print
					</NuxtLink>
				</AppPrintImageModal>
			</Transition>
		</section>
	</div>
</template>

<style scoped>
.container {
	background-color: var(--primary-color-dark);
	padding: 2rem;
}

section {
	margin: 0 auto;
	max-width: 70rem;
}

.intro {
	max-width: 45rem;
	margin: 0 auto 2rem;
	color: var(--primary-color-lightest);
	text-align: center;
}

.prints-grid {
	display: grid;
	grid-template-columns: repeat(4, 1fr);
	gap: 1.25rem;
	margin-top: 1.5rem;
}

@media (max-width: 1100px) {
	.prints-grid {
		grid-template-columns: repeat(2, 1fr);
	}
}

@media (max-width: 768px) {
	.prints-grid {
		grid-template-columns: 1fr;
		gap: 1.5rem;
	}
}

.print-card {
	cursor: pointer;
	display: flex;
	flex-direction: column;
	overflow: hidden;
	border-radius: 0.5rem;
	background-color: var(--primary-color-darker);
	color: var(--text-color);
	width: 100%;
	max-width: 20rem;
	margin: 0 auto;
	border: 2px solid transparent;
	transition: border 0.2s ease;
}

.print-card:hover {
	border-color: var(--secondary-color);
}

.print-card:focus-visible {
	outline: 2px solid var(--secondary-color);
	outline-offset: 2px;
}

.print-image-frame {
	display: flex;
	align-items: center;
	justify-content: center;
	height: 10rem;
	background-color: var(--primary-color);
}

.print-image {
	display: block;
	width: 100%;
	height: 100%;
	object-fit: cover;
}

.print-content {
	padding: 0.75rem;
	display: flex;
	flex-direction: column;
	flex-grow: 1;
}

.print-content h2 {
	margin-top: 0;
	margin-bottom: 0.25rem;
	font-size: 1.1rem;
	color: var(--primary-color-lightest);
}

.print-content p {
	flex-grow: 1;
	margin-bottom: 0.75rem;
	line-height: 1.5;
	font-size: 0.9rem;
	color: var(--text-color);
}

.print-content .print-size {
	flex-grow: 0;
	margin: auto 0 0;
	font-style: italic;
	font-size: 0.8rem;
	color: var(--primary-color-lighter);
}

.order-print-button {
	position: absolute;
	right: 1.5rem;
	bottom: 1rem;
	display: inline-block;
	padding: 0.5rem 1rem;
	border-radius: 0.2rem;
	border: 2px solid var(--secondary-color);
	background-color: transparent;
	color: var(--secondary-color);
	text-align: center;
	text-decoration: none;
}

.order-print-button:hover,
.order-print-button:focus {
	border-color: var(--secondary-color-dark);
	color: var(--secondary-color-dark);
}

.title-header {
	display: flex;
	justify-content: space-between;
	align-items: center;
	margin-bottom: 1.5rem;
}

@media (max-width: 768px) {
	.title-header {
		flex-direction: column-reverse;
		align-items: flex-start;
		gap: 1rem;
	}
}

h1 {
	margin-top: 0;
	margin-bottom: 0;
	color: var(--primary-color-lightest);
	font-size: 1.5rem;
	border-bottom: 3px solid var(--secondary-color);
	padding-bottom: 0.5rem;
	text-align: left;
	display: inline-block;
}

@media (max-width: 768px) {
	h1 {
		display: block;
		width: 100%;
	}
}

.back-button {
	display: inline-block;
	background-color: transparent;
	color: var(--primary-color-light);
	border: 2px solid var(--primary-color-light);
	text-decoration: none;
	padding: 0.4rem 0.8rem;
	border-radius: 0.3rem;
	transition: all 0.3s ease;
	white-space: nowrap;
	font-weight: 500;
	font-size: 0.9rem;
}

.back-button:hover,
.back-button:focus {
	background-color: var(--primary-color-light);
	color: white;
}
</style>
