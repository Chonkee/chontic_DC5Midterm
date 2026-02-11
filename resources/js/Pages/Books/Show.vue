<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link } from '@inertiajs/vue3';
import PrimaryButton from '@/Components/PrimaryButton.vue';

defineProps({
    book: {
        type: Object,
        required: true,
    },
});
</script>

<template>
    <Head :title="book.title" />

    <AuthenticatedLayout>
        <template #header>
            <h2 class="text-xl font-semibold leading-tight text-gray-800">
                {{ book.title }}
            </h2>
        </template>

        <div class="py-12">
            <div class="mx-auto max-w-4xl sm:px-6 lg:px-8">
                <div class="overflow-hidden bg-white shadow-sm sm:rounded-lg">
                    <div class="p-6 text-gray-900">
                        <div class="space-y-4">
                            <div class="border-b pb-4">
                                <h3 class="text-lg font-bold text-gray-800">{{ book.title }}</h3>
                            </div>
                            <div class="grid grid-cols-2 gap-4">
                                <div>
                                    <p class="text-sm text-gray-600"><strong>Author:</strong></p>
                                    <p class="text-gray-800">{{ book.author }}</p>
                                </div>
                                <div>
                                    <p class="text-sm text-gray-600"><strong>ISBN:</strong></p>
                                    <p class="text-gray-800">{{ book.isbn }}</p>
                                </div>
                                <div>
                                    <p class="text-sm text-gray-600"><strong>Published Year:</strong></p>
                                    <p class="text-gray-800">{{ book.published_year || 'N/A' }}</p>
                                </div>
                                <div>
                                    <p class="text-sm text-gray-600"><strong>Available Copies:</strong></p>
                                    <p :class="book.available_copies > 0 ? 'text-green-600 font-bold' : 'text-red-600 font-bold'">
                                        {{ book.available_copies }}
                                    </p>
                                </div>
                            </div>
                            <div v-if="book.description" class="border-t pt-4">
                                <p class="text-sm text-gray-600"><strong>Description:</strong></p>
                                <p class="text-gray-800 mt-2">{{ book.description }}</p>
                            </div>
                        </div>

                        <div class="mt-6 flex gap-4">
                            <Link :href="route('books.edit', book.id)">
                                <PrimaryButton>
                                    Edit Book
                                </PrimaryButton>
                            </Link>
                            <Link :href="route('books.index')" class="text-gray-500 hover:text-gray-700">
                                Back to Books
                            </Link>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
