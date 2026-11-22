<script setup lang="ts">
import { onMounted, ref } from "vue"

defineProps<{
	imageSources: string[]
	title: string
}>()

const emit = defineEmits<{
	close: []
}>()

const activeImageIndex = ref(0)
const closeButton = ref<HTMLButtonElement | null>(null)

function close() {
	emit("close")
}

onMounted(() => closeButton.value?.focus())
</script>

<template>
	<div
		class="print-modal__overlay"
		role="dialog"
		aria-modal="true"
		:aria-label="title"
		@click.self="close"
		@keydown.esc.window="close"
	>
		<div class="print-modal__dialog">
			<div class="print-modal__media">
				<div class="print-modal__image-frame">
					<img
						:src="imageSources[activeImageIndex]"
						:alt="title"
						class="print-modal__image"
					>
				</div>
				<div class="print-modal__thumbnails" role="group" :aria-label="`${title} images`">
					<button
						v-for="(imageSource, index) in imageSources"
						:key="imageSource"
						type="button"
						:aria-label="`Show image ${index + 1}`"
						:aria-pressed="activeImageIndex === index"
						:class="{ selected: activeImageIndex === index }"
						@click="activeImageIndex = index"
					>
						<img :src="imageSource" alt="">
					</button>
				</div>
			</div>
			<aside class="print-modal__details">
				<header class="print-modal__header">
					<h2>{{ title }}</h2>
					<button
						ref="closeButton"
						type="button"
						class="print-modal__close"
						aria-label="Close image preview"
						@click="close"
					>
						×
					</button>
				</header>
				<slot />
			</aside>
		</div>
	</div>
</template>

<style scoped>
.print-modal__overlay {
	position: fixed;
	inset: 0;
	z-index: 10001;
	display: flex;
	align-items: center;
	justify-content: center;
	padding: 1rem;
	background: rgb(0 0 0 / 60%);
}

.print-modal__dialog {
	--image-width: min(39vw, 32rem);

	display: flex;
	max-width: 95vw;
	max-height: 90vh;
	overflow: hidden;
	border-radius: 0.5rem;
	background: var(--primary-color-dark);
	box-shadow: 0 8px 30px rgb(0 0 0 / 40%);
}

.print-modal__media {
	display: flex;
	flex: 0 0 auto;
	flex-direction: column;
	align-items: center;
	justify-content: center;
	width: var(--image-width);
	min-width: 0;
	padding: 1.25rem 0.125rem 1.25rem 2rem;
}

.print-modal__image-frame {
	display: flex;
	align-items: center;
	justify-content: center;
	width: var(--image-width);
	aspect-ratio: 4 / 3;
	background: #858585;
}

.print-modal__image {
	display: block;
	width: 100%;
	height: 100%;
	object-fit: contain;
}

.print-modal__thumbnails {
	display: flex;
	justify-content: center;
	gap: 0.5rem;
	width: 100%;
	padding-top: 0.75rem;
}

.print-modal__thumbnails button {
	width: 4.5rem;
	height: 4.5rem;
	padding: 0.2rem;
	border: 2px solid var(--primary-color-light);
	border-radius: 0.25rem;
	background: #858585;
	cursor: pointer;
}

.print-modal__thumbnails button:hover,
.print-modal__thumbnails button:focus-visible,
.print-modal__thumbnails button.selected {
	border-color: var(--secondary-color);
	outline: none;
}

.print-modal__thumbnails img {
	display: block;
	width: 100%;
	height: 100%;
	object-fit: contain;
}

.print-modal__details {
	position: relative;
	align-self: stretch;
	min-width: 16rem;
	max-width: 24rem;
	overflow-y: auto;
	padding: 1.5rem 1.5rem 4.5rem;
	color: var(--primary-color-lightest);
}

.print-modal__header {
	display: flex;
	align-items: flex-start;
	justify-content: space-between;
	gap: 1rem;
}

.print-modal__header h2 {
	margin: 0 0 0.5rem;
}

.print-modal__close {
	flex: 0 0 auto;
	padding: 0;
	border: 0;
	background: transparent;
	color: var(--primary-color-lightest);
	font-size: 1.75rem;
	line-height: 1;
	cursor: pointer;
}

.print-modal__details :slotted(p) {
	line-height: 1.5;
}

.print-modal__details :slotted(.print-size) {
	color: var(--primary-color-lightest);
	font-size: 0.8rem;
	font-style: italic;
}

@media (max-width: 700px) {
	.print-modal__dialog {
		--image-width: min(62vw, 22.5rem);

		flex-direction: column;
		width: min(90vw, 34rem);
		max-height: 92vh;
		overflow-y: auto;
	}

	.print-modal__media {
		flex: 0 0 auto;
		align-self: center;
		padding: 1rem 0.125rem 0.5rem 0.75rem;
	}

	.print-modal__details {
		min-width: 0;
		max-width: none;
		padding: 1rem 1.25rem 4.5rem;
	}
}

.print-modal-enter-active,
.print-modal-leave-active {
	transition: opacity 220ms ease;
}

.print-modal-enter-from,
.print-modal-leave-to {
	opacity: 0;
}

.print-modal-enter-active .print-modal__dialog,
.print-modal-leave-active .print-modal__dialog {
	transition: transform 220ms ease;
}

.print-modal-enter-from .print-modal__dialog,
.print-modal-leave-to .print-modal__dialog {
	transform: scale(0.98);
}
</style>
