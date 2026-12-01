<template>
    <div class="filter-accordions">
        <div class="page__accordion">
            <base-accordion v-if="brands.length" ref="accordionBrands" accordion-title="Brands" accordion-dark-header="true">
                <div class="checkbox-wrapper">
                    <div class="checkbox" v-for="(b, i) in brandsFilter" :key="b.apiCode || i">
                        <input type="checkbox" v-model="b.clicked" :checked="b.clicked" @click="toggleFilterBrand(i)">
                        <span class="checkbox-label">{{ b.name }}</span>
                    </div>
                </div>
                <button v-if="isDesktop" @click="emitFiltered">Find</button>
            </base-accordion>
            <base-accordion v-if="categoriesFilter.length" ref="accordionCategories" accordion-title="Product Type" accordion-dark-header="true">
                <div class="checkbox-wrapper">
                    <div class="checkbox" v-for="(c, i) in categoriesFilter" :key="c.name">
                        <input type="checkbox" :checked="c.clicked" v-model="c.clicked" @click="toggleFilterCategory(i)">
                        <span class="checkbox-label">{{ c.name }}</span>
                    </div>
                </div>
                <button v-if="isDesktop" @click="emitFiltered">Find</button>
            </base-accordion>
            <base-accordion v-if="showGenders" ref="accordionGender" accordion-title="Gender" accordion-dark-header="true">
                <div class="checkbox-wrapper grid">
                    <div class="checkbox" v-for="g in genderFilter" :key="g.key">
                        <input type="checkbox" :checked="g.clicked" v-model="g.clicked" @click="toggleFilterGender(g.key)">
                        <span class="checkbox-label">{{ g.label }}</span>
                    </div>
                </div>
                <button v-if="isDesktop" @click="emitFiltered">Find</button>
            </base-accordion>
            <base-accordion v-if="colorOptions.length" ref="accordionColors" accordion-title="Color" accordion-dark-header="true">
                <div class="checkbox-wrapper color-grid">
                    <div :data-color="c.name" :class="['checkbox', {'unselectable': c.enabled != true}]" v-for="c in colorOptions" :key="c.key">
                        <input type="checkbox" :disabled="c.enabled != true" :checked="c.clicked" v-model="c.clicked" @click="toggleFilterColor(c.name)">
                        <span v-if="c.isMulti" class="checkbox-color multi-color"></span>
                        <span v-else class="checkbox-color" :style="{'background-color': c.code}"></span>
                    </div>
                </div>
                <button v-if="isDesktop" @click="emitFiltered">Find</button>
            </base-accordion>
            <base-accordion ref="accordionPrice" accordion-title="Price" accordion-dark-header="true">
                <div class="checkbox-wrapper">
                    <div class="checkbox" v-for="(p, i) in priceFilter" :key="i">
                        <input type="checkbox" v-model="p.clicked" :checked="p.clicked" @click="toggleFilterPrice(i)">
                        <span class="checkbox-label" v-if="p.isMax">> {{ currency(p.to) }}</span>
                        <span class="checkbox-label" v-if="!p.isMax">{{ currency(p.from) }} - {{ currency(p.to) }}</span>
                    </div>
                </div>
                <button v-if="isDesktop" @click="emitFiltered">Find</button>
            </base-accordion>
            <base-accordion ref="accordionRange" accordion-title="Range" accordion-dark-header="true">
                <div class="range-content">
                    <div class="range-wrapper">
                        <div class="range-item">
                            <input type="number" min="0" v-model="rangeFrom">
                            <span class="range-label">Min. amount</span>
                        </div>
                        <div class="range-divider">
                            <span class="material-icons">remove</span>
                        </div>
                        <div class="range-item">
                            <input type="number" min="0" v-model="rangeTo">
                            <span class="range-label">Max. amount</span>
                        </div>
                    </div>
                    <div class="range-buttons">
                        <div class="range-button lite" @click="resetMinMaxPrice()">Clear</div>
                        <div class="range-button" @click="findMinMaxPrice()">Find</div>
                    </div>
                </div>
            </base-accordion>
            <base-accordion v-if="!hideAvailability" 
                ref="accordionInventory" 
                accordion-title="Availability" 
                accordion-dark-header="true"
            >
                <div v-if="isFetchingInventories" class="checkbox-wrapper loading">
                    <small>Checking availability...</small>
                </div>
                <div v-else class="checkbox-wrapper">
                    <div class="checkbox checkbox-circle">
                        <input type="checkbox" :checked="available == 1" @click="setAvailability(1)">
                        <span class="checkbox-label">In-stock ({{ inStock }})</span>
                    </div>
                    <div class="checkbox checkbox-circle">
                        <input type="checkbox" :checked="available == 2" @click="setAvailability(2)">
                        <span class="checkbox-label">Out of stock ({{ outStock }})</span>
                    </div>
                </div>
                <!-- <div class="inventory-wrapper">
                    <div class="radio-list left-radio">
                        <div class="radio">
                            <input name="availability" type="radio" :value="1" v-model="available">
                            <span class="radio-label">In-stock ({{ inStock }})</span>
                        </div>
                        <div class="radio">
                            <input name="availability" type="radio" :value="2" v-model="available">
                            <span class="radio-label">Out of stock ({{ outStock }})</span>
                        </div>
                    </div>
                </div> -->
            </base-accordion>
        </div>
    </div>
</template>

<script>
import utility from "@/presentation/mixins/utility.js";
import { isEmpty } from "lodash";

export default {
    name: "FilterAccordion",
    mixins: [utility],
    props: {
		products: {
			type: Array,
			default: () => []
        },
        productsFiltered: {
			type: Array,
			default: () => []
        },
        brands: {
			type: Array,
			default: () => []
        },
        categories: {
			type: Array,
			default: () => []
        },
        hideAvailability: {
            type: Boolean,
            default: false,
        },
        selectedCategories: {
            type: Array,
            default: () => []
        },
        collectionType: {
            type: String,
            default: ""
        },
        collectionName: {
            type: String,
            default: ""
        },
        stockIn: {
            type: Number,
            default: 0
        },
        stockOut: {
            type: Number,
            default: 0
        },
        genders: {
            type: Array,
            default: () => []
        },
        colors: {
            type: Array,
            default: () => []
        },
        colorsList: {
            type: Array,
            default: () => []
        },
        availableColors: {
            type: Array,
            default: () => []
        },
        hideGenders: {
            type: Boolean,
            default: false
        }
	},
    data() {
        return {
            isDesktop: false,
            sortBy: {
                newest: {
                    clicked: true,
                    selected: true,
                    name: "Newest",
                },
                lowestPrice: {
                    clicked: false,
                    selected: false,
                    name: "Price (Lowest)",
                },
                highestPrice: {
                    clicked: false,
                    selected: false,
                    name: "Price (Highest)",
                },
                productAsc: {
                    clicked: false,
                    selected: false,
                    name: "Product Name (A-Z)",
                },
                productDesc: {
                    clicked: false,
                    selected: false,
                    name: "Product Name (Z-A)",
                },
                inStock: {
                    clicked: false,
                    selected: false,
                    name: "In Stock",
                },
            },
            priceFilter: [
                {
                    clicked: false,
                    from: 1,
                    to: 2000,
                    isMax: false,
                },
                {
                    clicked: false,
                    from: 2000,
                    to: 10000,
                    isMax: false,
                },
                {
                    clicked: false,
                    from: 10000,
                    to: 10000,
                    isMax: true,
                },
            ],
            rangeFrom: null,
            rangeTo: null,
            selectedPriceIndexes: [],
            selectedBrandIndexes: [],
            selectedCategoryIndexes: [],
            brandsFilter: [],
            categoriesFilter: [],
            available: 0,
            isFetchingInventories: false,
            inStock: 0,
            outStock: 0,
            genderFilter: [
                {key: "MALE", label: "Men", clicked: false},
                {key: "FEMALE", label: "Women", clicked: false},
                {key: "BOY", label: "Boy", clicked: false},
                {key: "GIRL", label: "Girl", clicked: false},
                {key: "UNISEX", label: "Unisex", clicked: false},
                {key: "UNISEX_KID", label: "Unisex Kid", clicked: false}
            ],
            selectedGenders: [],
            selectedColors: [],
            colorOptions: [],
            initialAvailableColors: []
        };
    },
    computed: {
        hideCategories(){
            return this.collectionType == 'category'
        },
        colorsAvailability(){
            return this.colorsList?.map((c) => c.name);
            // if(this.colorOptions?.some((s) => s.clicked)) return this.initialAvailableColors;
            // return this.availableColors
        },
        showGenders(){
            return !this.hideGenders && this.genderFilter.length > 0;
        },
        /*
        storeCategories() {
            return this.$store.getters.getCategories || [];
        },
        */
        categorySource() {
            if(this.hideCategories) return [];
            if (Array.isArray(this.categories) && this.categories.length) {
                return this.categories;
            }
            return [];
            /*
            if (Array.isArray(this.storeCategories) && this.storeCategories.length) {
                return this.storeCategories;
            }
            return this.categoriesFromProducts();
            */
        },
    },
    watch: {
        rangeFrom() {
            this.resetFilterPrice();
        },
        rangeTo() {
            this.resetFilterPrice();
        },
        available() {
            // Only emit when the user actually changes availability, not on setup.
        },
        categorySource: {
            handler() {
                this.initCategories();
            },
            immediate: true,
        },
        selectedCategories: {
            handler() {
                this.initCategories();
            },
        },
        products: {
            handler() {
                this.initCategories();
            },
        },
        brands: {
            handler() {
                this.initBrands();
            },
            immediate: true,
        },
        stockIn: {
            handler(){
                this.inStock = this.stockIn;
            },
            deep: true,
        },
        stockOut: {
            handler(){
                this.outStock = this.stockOut;
            },
            deep: true,
        },
        genders: {
            handler() {
                this.initGenders();
            },
            immediate: true,
        },
        colors: {
            handler() {
                this.initColors();
            },
            immediate: true,
        },
        availableColors: {
            handler() {
                if(!this.initialAvailableColors?.length) this.initialAvailableColors = this.availableColors;
                this.initColors();
            },
            immediate: true,
        },
        colorsList: {
            handler() {
                let currentColors = Array.from(new Set([...this.colors, ...this.selectedColors]));
                let hasDisabled = false;
                let hasClicked = false;
                this.colorOptions = this.colorsList.map((color) => {
                    const enabled = this.colorsAvailability?.map((c) => c?.toLowerCase()).includes(color.name?.toLowerCase()) ? true : false;
                    const clicked = currentColors?.map((c) => c?.toLowerCase())?.includes(color.name?.toLowerCase()) ? true : false;
                    if(clicked) hasClicked = true;
                    if(!enabled) hasDisabled = true;
                    return {
                        ...color,
                        key: color.name.split(' ').join('_'),
                        clicked: enabled ? clicked : false,
                        enabled: hasClicked ? true : enabled
                    }
                })
                this.$nextTick(() => {
                    if(hasDisabled) this.emitSelection();
                    if (this.$refs.accordionColors) {
                        this.$refs.accordionColors.isClosed = true;
                    }
                })
            },
            immediate: true,
        },
        hideGenders: {
            handler(){
                this.$nextTick(() => {
                    if(this.hideGenders) return;
                    if (this.$refs.accordionGender) {
                        this.$refs.accordionGender.isClosed = true;
                    }
                });
            },
            immediate: true,
        }
    },
    methods: {
        categoriesFromProducts() {
            const products = this.products || [];
            const byId = new Map((this.storeCategories || []).map((c) => [c.id, c]));
            const seen = new Set();
            const out = [];
            for (let p = 0; p < products.length; p++) {
                const list = products[p]?.categories || [];
                for (let i = 0; i < list.length; i++) {
                    const entry = list[i];
                    let cat = null;
                    if (entry && typeof entry === "object") cat = entry;
                    else cat = byId.get(entry);
                    const name = cat?.name;
                    if (!name || seen.has(name)) continue;
                    seen.add(name);
                    out.push(cat);
                }
            }
            return out;
        },
        initBrands(){
            if (!isEmpty(this.brands)) {
                this.brandsFilter = this.brands.map((it) => {
                    const isClicked = this.brandsFilter.find((b) => b.apiCode == it.apiCode)?.clicked;
                    return {
                        ...it,
                        clicked: isClicked == true,
                    };
                }).sort((a, b) => a.name.localeCompare(b.name));
                this.$nextTick(() => {
                    if (!isEmpty(this.brands) && this.$refs.accordionBrands) this.$refs.accordionBrands.isClosed = true;
                })
            }
        },
        initCategories(){
            if(this.hideCategories) {
                this.categoriesFilter = [];
                this.selectedCategoryIndexes = [];
                return;
            }
            const source = Array.isArray(this.categorySource) ? this.categorySource : [];
            if (!source.length) return;
            const selectedIds = this.selectedCategories || [];
            const prev = this.categoriesFilter || [];
            const cats = [];
            const seen = new Set();
            for (let i = 0; i < source.length; i++) {
                const it = source[i];
                if (!it) continue;
                const name = it.name || it.categoryName || it.title;
                if (name == null || seen.has(name)) continue;
                seen.add(name);
                const wasClicked = prev.find((c) => c.name == name)?.clicked;
                cats.push({
                    ...it,
                    name,
                    clicked: wasClicked == true || selectedIds.includes(it.name),
                });
            }
            cats.sort((a, b) => String(a?.name || "").localeCompare(String(b?.name || "")));
            if (!isEmpty(selectedIds)) {
                const ctx = [];
                for (let i = 0; i < cats.length; i++) {
                    if (cats[i].clicked) ctx.push(i);
                }
                this.selectedCategoryIndexes = ctx;
            }
            this.categoriesFilter = cats;
            this.$nextTick(() => {
                if (this.categoriesFilter.length && this.$refs.accordionCategories) {
                    this.$refs.accordionCategories.isClosed = true;
                }
            });
        },
        setAvailability(val) {
            if (val == this.available) this.available = 0;
            else this.available = val;
            this.emitFiltered();
        },
        resetAll() {
            this.resetFilterPrice();
            this.resetFilterBrand();
            this.resetFilterCategories();
            this.rangeFrom = null;
            this.rangeTo = null;
            this.available = 0;
        },
        resetFilterPrice() {
            this.selectedPriceIndexes = [];
            this.priceFilter.map((it) => {
                it.clicked = false;
                return it;
            });
        },
        resetFilterBrand() {
            if (isEmpty(this.brandsFilter)) return;
            this.selectedBrandIndexes = [];
            this.brandsFilter.map((it) => {
                it.clicked = false;
                return it;
            });
        },
        resetFilterCategories() {
            if (isEmpty(this.categoriesFilter)) return;
            this.selectedCategoryIndexes = [];
            this.categoriesFilter.map((it) => {
                it.clicked = false;
                return it;
            });
        },
        resetMinMaxPrice() {
            if (!this.rangeFrom && !this.rangeTo) return;
            this.rangeFrom = null;
            this.rangeTo = null;
            this.resetFilterPrice();
            // this.emitFiltered();
        },
        findMinMaxPrice() {
            // if (!this.rangeFrom) return;
            this.resetFilterPrice();
            this.emitFiltered(true);
        },
        toggleFilterBrand(index) {
            let ix = this.selectedBrandIndexes.indexOf(index);
            if (ix >= 0) this.selectedBrandIndexes.splice(ix, 1);
            else this.selectedBrandIndexes.push(index);
            this.emitSelection();
        },
        toggleFilterCategory(index) {
            let ix = this.selectedCategoryIndexes.indexOf(index);
            if (ix >= 0) this.selectedCategoryIndexes.splice(ix, 1);
            else this.selectedCategoryIndexes.push(index);
            this.emitSelection();
        },
        toggleFilterPrice(index) {
            let ix = this.selectedPriceIndexes.indexOf(index);
            if (ix >= 0) this.selectedPriceIndexes.splice(ix, 1);
            else this.selectedPriceIndexes.push(index);
            this.emitSelection();
        },
        toggleFilterGender(key) {
            let ix = this.selectedGenders.findIndex((g) => g == key);
            if(ix >= 0) this.selectedGenders.splice(ix, 1);
            else this.selectedGenders.push(key);
            this.emitSelection();
        },
        toggleFilterColor(colorName) {
            let ix = this.selectedColors.findIndex((color) => color.toLowerCase() == colorName?.toLowerCase());
            if(ix >= 0) this.selectedColors.splice(ix, 1);
            else this.selectedColors.push(colorName);
            this.emitSelection();
        },
        initGenders(){
            for(let i = 0; i < this.genderFilter.length; i++){
                this.genderFilter[i].clicked = this.genders?.length > 0 && this.genders.includes(this.genderFilter[i].key);
            }
        },
        initColors(){
            this.selectedColors = this.colors;
            let hasDisabled = false;
            this.colorOptions = this.colorsList.map((color) => {
                const enabled = this.colorsAvailability?.map((c) => c?.toLowerCase()).includes(color.name?.toLowerCase()) ? true : false;
                if(!enabled) hasDisabled = true;
                return {
                    ...color,
                    key: color.name.split(' ').join('_'),
                    clicked: enabled ? (this.selectedColors?.map((c) => c?.toLowerCase())?.includes(color.name?.toLowerCase()) ? true : false) : false,
                    enabled: enabled
                }
            })
            this.$nextTick(() => {
                if(hasDisabled) this.emitSelection();
            })
        },
        transferPayload(payload) {
            if (!payload) return;
            this.rangeFrom = payload.range.from;
            this.rangeTo = payload.range.to;
            this.available = payload.available;
            this.selectedPriceIndexes = payload.selectedPriceIndexes;
            this.selectedBrandIndexes = payload.selectedBrandIndexes;
            this.selectedCategoryIndexes = payload.selectedCategoryIndexes;
            this.selectedGenders = payload.selectedGenders;
            this.selectedColors = payload.selectedColors;
            this.priceFilter.map((it, ix) => {
                it.clicked = this.selectedPriceIndexes.indexOf(ix) > -1;
                return it;
            });
            this.brandsFilter.map((it, ix) => {
                it.clicked = this.selectedBrandIndexes.indexOf(ix) > -1;
                return it;
            });
            this.categoriesFilter.map((it, ix) => {
                it.clicked = this.selectedCategoryIndexes.indexOf(ix) > -1;
                return it;
            });
        },
        emitSelection(){
            let payload = this.mapPayload();
            this.$emit('emitSelection', payload);
        },
        mapPayload(isMinAndMaxPrice){
            let prices = [];
            let brands = [];
            if (this.selectedPriceIndexes.length > 0) {
                this.selectedPriceIndexes.forEach((it) => {
                    prices.push(this.priceFilter[it]);
                });
            }
            if (this.selectedBrandIndexes.length > 0) {
                this.selectedBrandIndexes.forEach((it) => {
                    brands.push(this.brandsFilter[it]);
                });
            }

            let payload = {
                range: {
                    from: this.rangeFrom,
                    to: this.rangeTo
                },
                prices: prices,
                brands: this.brandsFilter.filter((it) => it.clicked),
                categories: this.categoriesFilter.filter((it) => it.clicked)?.map((it) => ({name: it.name})),
                selectedPriceIndexes: this.selectedPriceIndexes,
                selectedBrandIndexes: this.selectedBrandIndexes,
                selectedCategoryIndexes: this.selectedCategoryIndexes,
                available: this.available,
                isMinAndMaxPrice: isMinAndMaxPrice == true,
                selectedGenders: this.selectedGenders,
                selectedColors: this.selectedColors
            }
            return payload;
        },
        emitFiltered(isMinAndMaxPrice) {
            let payload = this.mapPayload(isMinAndMaxPrice);
            this.$emit('filterProducts', payload, (res) => {
                this.inStock = res?.inStockCount || 0;
                this.outStock = res?.outStockCount || 0;
            });
        },
        goToCategory(name) {
            let slug = this.slugName(name);
            this.goToWithParams('CollectionsPage', {
                collectionType: 'category',
                collectionName: slug,
            });
        }
    },
    created() {
        this.isDesktop = window.innerWidth >= 672;
        window.addEventListener('resize', () => {
            this.isDesktop = window.innerWidth >= 672;
        });
        this.initCategories();
        this.initBrands();
        this.$nextTick(() => {
            if (this.$refs.accordionPrice) this.$refs.accordionPrice.isClosed = true;
            if (this.$refs.accordionRange) this.$refs.accordionRange.isClosed = true;
            if (this.$refs.accordionCategories && this.categoriesFilter.length) {
                this.$refs.accordionCategories.isClosed = true;
            }
            if (this.$refs.accordionGender) {
                this.$refs.accordionGender.isClosed = true;
            }
            if (!this.hideAvailability && this.$refs.accordionInventory) {
                this.$refs.accordionInventory.isClosed = true;
            }
        });
    },
    mounted() {
        this.initCategories();
        this.initBrands();
    }
};
</script>

<style scoped lang="scss">
    @keyframes fetching {
        100% {
            transform: rotate(360deg);
            -webkit-transform: rotate(360deg);
        }
    }
    @-webkit-keyframes fetching {
        100% {
            transform: rotate(360deg);
            -webkit-transform: rotate(360deg);
        }
    }
    .filter-accordions {
        width: 100%;
        display: flex;
        flex-direction: column;
        gap: 24px;
        .checkbox-wrapper {
            display: flex;
            flex-direction: column;
            background: $white;
            padding: 16px;
            border-radius: 8px;
            border: 1px solid $secondary-color-20;
            max-height: 250px;
            overflow: hidden;
            overflow-y: auto;
            &:is(.color-grid){
                display: flex;
                flex-direction: row !important;
                justify-content: space-between;
                flex-wrap: wrap;
                gap: 10px;
                .checkbox-color {
                    min-width: 35px;
                    min-height: 35px;
                    max-width: 35px;
                    max-height: 35px;
                    border-radius: 50%;
                    overflow: hidden;
                    display: inline-block;
                    border: 1px solid $secondary-color-20;
                    &:is(.multi-color) {
                        background: linear-gradient(90deg, #de0404 25%, #c33737 25%, #e8f075 50%, #c1b50f 50%, #85dceb 75%, #99ebc3 75%, #1fa4a2 100%);
                        background-size: 35px 35px;
                    }
                    &::before {
                        content: "" !important;
                        min-width: inherit;
                        min-height: inherit;
                        max-width: inherit;
                        max-height: inherit;
                        border-radius:inherit;
                        background: inherit;
                    }
                }
                input[type="checkbox"]:is(:checked) + .checkbox-color {
                    border-color: $main-blue;
                    box-shadow: 0px 0px 0px 2px $main-blue;
                    -webkit-box-shadow: 0px 0px 0px 2px $main-blue;
                }
            }
            &:is(.grid){
                display: grid;
                grid-template-columns: 1fr 1fr;
                gap: 20px;
            }
            &.loading {
                position: relative;
                align-items: center;
                justify-content: center;
                padding: 32px !important;
                &::before {
                    content: "";
                    width: 25px;
                    height: 25px;
                    border: 2px solid $secondary-color-20;
                    border-left-color: transparent;
                    border-radius: 50%;
                    transition: all 0.3s ease-in-out;
                    -webkit-transition: all 0.3s ease-in-out;
                    animation: fetching 1s linear infinite;
                    -webkit-animation: fetching 1s linear infinite;
                }
            }
            & + button {
                margin-top: 10px;
                cursor: pointer;
            }
        }
        .range-content {
            display: flex;
            flex-direction: column;
            gap: 12px;
            background: $white;
            padding: 24px 16px;
            border-radius: 8px;
            border: 1px solid $secondary-color-20;
            .range-wrapper {
                width: 100%;
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 12px;
                .range-divider {
                    font-size: 1.5em;
                    font-family: 'Berthold Akzidenz Grotesk Medium', sans-serif;
                    display: flex;
                    align-items: flex-start;
                    justify-content: center;
                    position: relative;
                }
                .range-item {
                    display: flex;
                    flex-direction: column;
                    gap: 8px;
                    position: relative;
                    input {
                        padding: 8px 16px;
                        border-radius: 12px;
                        border: 1px solid $secondary-color-20;
                        outline: none;
                        width: 100%;
                        &:focus {
                            border-color: $secondary-color-40;
                        }
                    }
                    .range-label {
                        color: $secondary-color-60;
                        font-size: small;
                        position: absolute;
                        background: $white;
                        left: 0;
                        bottom: -24px;
                        width: fit-content;
                        white-space: nowrap;
                    }
                }
            }
            .range-buttons {
                margin-top: 24px;
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 12px;
                .range-button {
                    padding: 12px 24px;
                    border-radius: 8px;
                    background: $brown-dark;
                    color: $white;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    cursor: pointer;
                    font-family: 'Berthold Akzidenz Grotesk Medium', sans-serif;
                    flex: 1;
                    &:hover {
                        opacity: 0.7;
                    }
                    &.lite {
                        color: $brown-dark;
                        background: $white;
                        border: 1px solid $brown-dark;
                    }
                }
            }
        }
    }
</style>