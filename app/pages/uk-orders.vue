<script setup lang="ts">
import InfoPopover from "~/components/app/InfoPopover.vue"
import { onMounted, onUnmounted, ref } from "vue"
import printsData from "~/data/prints.json"

interface Print {
	id: string
	title: string
	blurb: string
	size: "A4" | "A5"
}

const prints = printsData as Print[]

useSeoMeta({
	title: "UK Orders",
	description: "Enquire about ordering physical Ways Unseen tabletop games, zines, and map products in the UK.",
})

const route = useRoute()
const creationId = computed(() => {
	const value = route.query.creationId
	return typeof value === "string" ? value : ""
})
const backToCreationHref = computed(() => creationId.value ? `/creations/${creationId.value}` : "/creations")
const printId = computed(() => {
	const value = route.query.printId
	return typeof value === "string" ? value : ""
})

const formStatus = ref("")
const isSubmitting = ref(false)
const includePrints = ref(false)
const selectedPrintIds = ref<string[]>([])
const isPrintDropdownOpen = ref(false)
const printSelectionRef = ref<HTMLElement | null>(null)
const selectedPrintTitles = computed(() => prints
	.filter(print => selectedPrintIds.value.includes(print.id))
	.map(print => print.title))

function handleOutsidePrintDropdownClick(event: MouseEvent) {
	if (event.target instanceof Node && !printSelectionRef.value?.contains(event.target)) {
		isPrintDropdownOpen.value = false
	}
}

onMounted(() => document.addEventListener("click", handleOutsidePrintDropdownClick))
onUnmounted(() => document.removeEventListener("click", handleOutsidePrintDropdownClick))

watch(printId, (id) => {
	if (prints.some(print => print.id === id)) {
		includePrints.value = true
		selectedPrintIds.value = [id]
	}
}, { immediate: true })

watch(includePrints, (isIncluded) => {
	if (!isIncluded) {
		selectedPrintIds.value = []
		isPrintDropdownOpen.value = false
	}
})

const handleSubmit = async (event: Event) => {
	const form = event.target as HTMLFormElement
	const formData = new FormData(form)
	if (includePrints.value && selectedPrintTitles.value.length > 0) {
		formData.set("selected-prints", selectedPrintTitles.value.join(", "))
	}

	isSubmitting.value = true
	formStatus.value = ""

	try {
		const response = await fetch("/__forms.html", {
			method: "POST",
			headers: { "Content-Type": "application/x-www-form-urlencoded" },
			body: new URLSearchParams([...formData.entries()] as [string, string][]).toString(),
		})

		if (response.ok) {
			formStatus.value = "success"
			form.reset()
			includePrints.value = false
			selectedPrintIds.value = []
			isPrintDropdownOpen.value = false
		}
		else {
			formStatus.value = "error"
			console.error("Form submission failed:", response.status, response.statusText)
		}
	}
	catch (error) {
		formStatus.value = "error"
		console.error("Form submission error:", error)
	}
	finally {
		isSubmitting.value = false
	}
}
</script>

<template>
	<div class="container">
		<main class="uk-orders">
			<section class="section-container">
				<div class="title-header">
					<h1 class="uk-orders-title">
						UK Orders
					</h1>
					<NuxtLink
						v-if="creationId"
						:to="backToCreationHref"
						class="back-button"
					>
						← Back to Creation
					</NuxtLink>
				</div>
				<p>
					If you're in the UK and are interested in ordering some physical products from me,
					complete the following form. I'll let you know the total cost, including postage,
					via email.
				</p>
				<p>
					Thanks for your interest and, if you have any questions, you can note them in the comments / questions section below!
				</p>
				<form
					name="uk-orders"
					@submit.prevent="handleSubmit"
				>
					<input
						type="hidden"
						name="form-name"
						value="uk-orders"
					>
					<div class="uk-orders-field">
						<label for="email">Email</label>
						<input
							id="email"
							name="email"
							type="email"
							required
						>
					</div>
					<fieldset class="uk-orders-fieldset">
						<legend>Products</legend>
						<div class="checkbox-group">
							<label>
								<input
									type="checkbox"
									name="d12-locations"
									value="yes"
								>
								D12 Locations zine - £8
							</label>
							<label>
								<input
									type="checkbox"
									name="d12-locations-2"
									value="yes"
								>
								D12 Locations II zine - £8
							</label>
							<label>
								<input
									type="checkbox"
									name="mini-cave"
									value="yes"
								>
								Mini Cave zine - £5
								<InfoPopover text="This zine contains maps and tables from the Subterranean Map Pack." />
							</label>
							<label>
								<input
									type="checkbox"
									name="dungeon-tiles-1"
									value="yes"
								>
								Dungeon Tiles Set 1 - £7
								<InfoPopover text="The Dungeon Tile Set is split into two physical packs, each containing 13 cards." />
							</label>
							<label>
								<input
									type="checkbox"
									name="dungeon-tiles-2"
									value="yes"
								>
								Dungeon Tiles Set 2 - £7
							</label>
							<label>
								<input
									type="checkbox"
									name="forest-tiles-1"
									value="yes"
								>
								Forest Tiles Set 1 - £7
								<InfoPopover text="The Forest Tile Set is split into two physical packs, each containing 13 cards." />
							</label>
							<label>
								<input
									type="checkbox"
									name="forest-tiles-2"
									value="yes"
								>
								Forest Tiles Set 2 - £7
							</label>
							<label>
								<input
									type="checkbox"
									name="four-adventure-bookmarks"
									value="yes"
								>
								Four Adventure Bookmarks - £6
							</label>
							<label>
								<input
									type="checkbox"
									name="new-york-zombies"
									value="yes"
								>
								New York Zombies - £5
							</label>
							<label>
								<input
									type="checkbox"
									name="ruined-words-1"
									value="yes"
								>
								Ruined Words - Issue 1 - £6
							</label>
							<label>
								<input
									v-model="includePrints"
									type="checkbox"
									name="prints"
									value="yes"
								>
								Prints - £7 for A5 / £10 for A4
							</label>
							<div
								v-if="includePrints"
								ref="printSelectionRef"
								class="print-selection"
							>
								<button
									type="button"
									class="print-dropdown-toggle"
									:aria-expanded="isPrintDropdownOpen"
									aria-controls="print-options"
									@click="isPrintDropdownOpen = !isPrintDropdownOpen"
								>
									<span class="print-dropdown-label">
										{{ selectedPrintTitles.length ? selectedPrintTitles.join(", ") : "Select prints" }}
									</span>
									<span
										class="print-dropdown-arrow"
										aria-hidden="true"
									>{{ isPrintDropdownOpen ? "▲" : "▼" }}</span>
								</button>
								<div
									v-if="isPrintDropdownOpen"
									id="print-options"
									class="print-dropdown-options"
								>
									<label
										v-for="print in prints"
										:key="print.id"
										class="print-option"
									>
										<input
											v-model="selectedPrintIds"
											type="checkbox"
											name="selected-prints"
											:value="print.id"
										>
										{{ print.title }}
									</label>
								</div>
							</div>
						</div>
					</fieldset>
					<div class="uk-orders-field">
						<label for="comments">Comments / Questions</label>
						<textarea
							id="comments"
							name="comments"
							rows="5"
						/>
					</div>
					<div class="button-container">
						<button
							type="submit"
							:disabled="isSubmitting"
						>
							<span v-if="!isSubmitting">Submit request</span>
							<span
								v-else
								class="loading-content"
							>
								<span class="spinner" />
								Sending...
							</span>
						</button>
					</div>
					<div
						v-if="formStatus === 'success'"
						class="form-message success"
					>
						Thank you! Your order enquiry has been sent successfully.
					</div>
					<div
						v-if="formStatus === 'error'"
						class="form-message error"
					>
						Sorry, there was an error sending your enquiry. Please try again or email <a href="mailto:ways.unseen@gmail.com">ways.unseen@gmail.com</a> directly.
					</div>
				</form>
			</section>
		</main>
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

.title-header {
display: grid;
grid-template-columns: 1fr auto;
align-items: center;
margin-bottom: 1.5rem;
}

.uk-orders-title {
grid-column: 1 / -1;
margin: 0;
text-align: center;
color: var(--secondary-color);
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
justify-self: end;
grid-column: 2;
grid-row: 1;
}

.back-button:hover,
.back-button:focus {
background-color: var(--primary-color-light);
color: white;
}

.uk-orders p {
max-width: 45rem;
margin: 1rem auto;
}

.uk-orders form {
margin: 1rem auto;
max-width: 45rem;
}

.uk-orders-field {
display: flex;
flex-direction: column;
}

.uk-orders-field label {
margin-bottom: 0.15rem;
}

.uk-orders input[type="email"],
.uk-orders textarea {
background-color: var(--primary-color-darker);
border: none;
border-radius: 0.2rem;
color: var(--primary-color-lightest);
padding: 0.5rem;
margin-bottom: 1rem;
margin-top: 0;
}

.print-selection {
position: relative;
align-self: flex-start;
margin: 0.5rem 0 0 1.5rem;
width: 100%;
max-width: 48rem;
min-width: 0;
box-sizing: border-box;
}

.print-dropdown-toggle {
display: grid;
grid-template-columns: minmax(0, 1fr) auto;
align-items: center;
width: 100%;
min-width: 0;
max-width: 100%;
box-sizing: border-box;
text-align: left;
overflow: hidden;
background-color: var(--primary-color-darker);
}

.print-dropdown-options {
position: absolute;
z-index: 2;
top: calc(100% + 0.25rem);
left: 0;
right: 0;
max-height: 14rem;
overflow-y: auto;
padding: 0.5rem;
background-color: var(--primary-color-darker);
border: 1px solid var(--primary-color-lighter);
border-radius: 0.2rem;
box-shadow: 0 0.25rem 0.75rem rgb(0 0 0 / 30%);
}

.print-dropdown-arrow {
	padding-left: 0.75rem;
	font-size: 0.7rem;
}

.print-dropdown-label {
	min-width: 0;
	white-space: normal;
	overflow-wrap: anywhere;
}

.uk-orders .print-dropdown-toggle {
	background-color: var(--primary-color-darker);
}

.print-dropdown-options .print-option {
display: flex;
align-items: center;
gap: 0.5rem;
padding: 0.4rem;
cursor: pointer;
}

.print-option input[type="checkbox"] {
accent-color: var(--secondary-color);
width: 1rem;
height: 1rem;
flex-shrink: 0;
}

.uk-orders-fieldset {
border: 1px solid var(--primary-color-lighter);
border-radius: 0.2rem;
margin-bottom: 1rem;
padding: 0.75rem 1rem;
}

.uk-orders-fieldset legend {
padding: 0 0.4rem;
}

.checkbox-group {
display: flex;
flex-direction: column;
gap: 0.6rem;
margin-top: 0.25rem;
}

.checkbox-group label {
display: flex;
align-items: center;
gap: 0.5rem;
cursor: pointer;
}

.checkbox-group input[type="checkbox"] {
accent-color: var(--secondary-color);
width: 1rem;
height: 1rem;
flex-shrink: 0;
}

.uk-orders button {
background-color: var(--secondary-color);
border: 0;
border-radius: 0.2rem;
color: var(--primary-color-lightest);
cursor: pointer;
padding: 0.5rem 1.2rem;
width: auto;
min-width: 120px;
}

.uk-orders button:hover:not(:disabled) {
background-color: var(--secondary-color-dark);
}

.uk-orders button:disabled {
opacity: 0.7;
cursor: not-allowed;
}

.loading-content {
display: flex;
align-items: center;
gap: 0.5rem;
}

.spinner {
width: 14px;
height: 14px;
border: 2px solid var(--primary-color-lightest);
border-top-color: transparent;
border-radius: 50%;
animation: spin 0.9s linear infinite;
}

@keyframes spin {
to {
transform: rotate(360deg);
}
}

.form-message {
background-color: var(--primary-color);
border: 1px solid var(--primary-color-lighter);
border-radius: 0.5rem;
margin-top: 1rem;
max-width: 45rem;
padding: 1rem;
text-align: center;
}

.form-message.success {
background-color: rgba(34, 197, 94, 0.15);
border-color: rgba(34, 197, 94, 0.4);
color: rgb(34, 197, 94);
}

.form-message.error {
background-color: rgba(239, 68, 68, 0.15);
border-color: rgba(239, 68, 68, 0.4);
color: rgb(239, 68, 68);
}

.button-container {
display: flex;
justify-content: flex-end;
}
</style>
