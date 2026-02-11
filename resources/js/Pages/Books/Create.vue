<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, useForm, Link } from '@inertiajs/vue3';
import InputError from '@/Components/InputError.vue';
import InputLabel from '@/Components/InputLabel.vue';
import PrimaryButton from '@/Components/PrimaryButton.vue';
import TextInput from '@/Components/TextInput.vue';
import { ref } from 'vue';

const form = useForm({
    title: '',
    author: '',
    isbn: '',
    published_year: '',
    available_copies: 1,
    description: '',
});

const isSubmitting = ref(false);

const submit = () => {
    isSubmitting.value = true;
    form.post(route('books.store'), {
        onFinish: () => {
            isSubmitting.value = false;
        },
    });
};
</script>

<template>
    <Head title="Create Book" />

    <AuthenticatedLayout>
        <template #header>
            <h2 class="text-xl font-semibold leading-tight text-gray-800">
                Create New Book
            </h2>
        </template>

        <div class="py-12">
            <div class="mx-auto max-w-2xl sm:px-6 lg:px-8">
                <div class="overflow-hidden bg-white shadow-sm sm:rounded-lg">
                    <form @submit.prevent="submit" class="p-6 space-y-6">
                        <!-- Title -->
                        <div>
                            <InputLabel for="title" value="Title" />
                            <TextInput
                                id="title"
                                v-model="form.title"
                                type="text"
                                class="mt-1 block w-full"
                                required
                            />
                            <InputError :message="form.errors.title" class="mt-2" />
                        </div>

                        <!-- Author -->
                        <div>
                            <InputLabel for="author" value="Author" />
                            <TextInput
                                id="author"
                                v-model="form.author"
                                type="text"
                                class="mt-1 block w-full"
                                required
                            />
                            <InputError :message="form.errors.author" class="mt-2" />
                        </div>

                        <!-- ISBN -->
                        <div>
                            <InputLabel for="isbn" value="ISBN" />
                            <TextInput
                                id="isbn"
                                v-model="form.isbn"
                                type="text"
                                class="mt-1 block w-full"
                                required
                            />
                            <InputError :message="form.errors.isbn" class="mt-2" />
                        </div>

                        <!-- Published Year -->
                        <div>
                            <InputLabel for="published_year" value="Published Year" />
                            <TextInput
                                id="published_year"
                                v-model="form.published_year"
                                type="number"
                                class="mt-1 block w-full"
                                min="1000"
                                max="2999"
                            />
                            <InputError :message="form.errors.published_year" class="mt-2" />
                        </div>

                        <!-- Available Copies -->
                        <div>
                            <InputLabel for="available_copies" value="Available Copies" />
                            <TextInput
                                id="available_copies"
                                v-model="form.available_copies"
                                type="number"
                                class="mt-1 block w-full"
                                required
                                min="0"
                            />
                            <InputError :message="form.errors.available_copies" class="mt-2" />
                        </div>

                        <!-- Description -->
                        <div>
                            <InputLabel for="description" value="Description" />
                            <textarea
                                id="description"
                                v-model="form.description"
                                class="mt-1 block w-full border-gray-300 rounded-md shadow-sm focus:border-indigo-500 focus:ring-indigo-500"
                                rows="4"
                            ></textarea>
                            <InputError :message="form.errors.description" class="mt-2" />
                        </div>

                        <!-- Form Actions -->
                        <div class="flex gap-4 items-center">
                            <PrimaryButton :disabled="form.processing || isSubmitting">
                                {{ isSubmitting ? 'Creating...' : 'Create Book' }}
                            </PrimaryButton>
                            <Link :href="route('books.index')" class="text-gray-500 hover:text-gray-700">
                                Cancel
                            </Link>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
