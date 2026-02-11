<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, usePage } from '@inertiajs/vue3';
import PrimaryButton from '@/Components/PrimaryButton.vue';

defineProps({
    books: {
        type: Array,
        required: true,
    },
});

const page = usePage();
const auth = page.props.auth;
</script>

<template>
    <Head title="Books" />

    <AuthenticatedLayout>
        <template #header>
            <div class="flex items-center justify-between">
                <h2 class="text-xl font-semibold leading-tight text-gray-800">
                    Library Books
                </h2>
                <Link :href="route('books.create')">
                    <PrimaryButton>
                        + Add New Book
                    </PrimaryButton>
                </Link>
            </div>
        </template>

        <div class="py-12">
            <div class="mx-auto max-w-7xl sm:px-6 lg:px-8">
                <div class="overflow-hidden bg-white shadow-sm sm:rounded-lg">
                    <div class="p-6 text-gray-900">
                        <div v-if="books.length === 0" class="text-center py-8">
                            <p class="text-gray-500">No books found. Click "Add New Book" to create one.</p>
                        </div>
                        <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                            <div
                                v-for="book in books"
                                :key="book.id"
                                class="bg-white border border-gray-200 rounded-lg shadow-md p-6 hover:shadow-lg transition duration-300"
                            >
                                <h3 class="text-lg font-bold text-gray-800 mb-2">
                                    {{ book.title }}
                                </h3>
                                <p class="text-gray-600 text-sm mb-2">
                                    <strong>Author:</strong> {{ book.author }}
                                </p>
                                <p class="text-gray-600 text-sm mb-2">
                                    <strong>ISBN:</strong> {{ book.isbn }}
                                </p>
                                <p v-if="book.published_year" class="text-gray-600 text-sm mb-2">
                                    <strong>Published:</strong> {{ book.published_year }}
                                </p>
                                <p class="text-gray-600 text-sm mb-4">
                                    <strong>Available Copies:</strong>
                                    <span :class="book.available_copies > 0 ? 'text-green-600' : 'text-red-600'">
                                        {{ book.available_copies }}
                                    </span>
                                </p>
                                <p v-if="book.description" class="text-gray-500 text-sm mb-4 line-clamp-3">
                                    {{ book.description }}
                                </p>
                                <div class="flex gap-2">
                                    <Link
                                        :href="route('books.edit', book.id)"
                                        class="px-3 py-1 text-sm bg-blue-500 text-white rounded hover:bg-blue-600 transition"
                                    >
                                        Edit
                                    </Link>
                                    <button
                                        @click="deleteBook(book.id)"
                                        class="px-3 py-1 text-sm bg-red-500 text-white rounded hover:bg-red-600 transition"
                                    >
                                        Delete
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>

<style scoped>
.line-clamp-3 {
    display: -webkit-box;
    -webkit-line-clamp: 3;
    -webkit-box-orient: vertical;
    overflow: hidden;
}
</style>
