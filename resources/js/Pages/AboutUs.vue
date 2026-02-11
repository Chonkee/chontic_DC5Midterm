<script setup>
import { Head, Link } from '@inertiajs/vue3';
import SecondaryButton from '@/Components/SecondaryButton.vue';
</script>

<template>
    <Head title="About Us" />
    <div class="bg-white text-gray-900 dark:bg-gray-900 dark:text-white">
        <div class="relative flex min-h-screen flex-col items-center justify-center selection:bg-[#FF2D20] selection:text-white px-6">
            <div class="relative w-full max-w-2xl px-6 lg:max-w-7xl">
                <!-- Header with Navigation -->
                <header class="flex items-center justify-between py-10">
                    <Link href="/" class="text-lg font-bold text-gray-900 dark:text-white">
                        📚 Library System
                    </Link>
                    <nav class="flex gap-4">
                        <Link href="/" class="text-sm text-gray-600 dark:text-gray-300 hover:text-gray-900 dark:hover:text-white">
                            Home
                        </Link>
                        <Link href="/login" class="text-sm text-gray-600 dark:text-gray-300 hover:text-gray-900 dark:hover:text-white">
                            Login
                        </Link>
                    </nav>
                </header>

                <!-- Main Content -->
                <div class="space-y-12 py-12">
                    <!-- Hero Section -->
                    <div class="text-center space-y-4">
                        <h1 class="text-4xl md:text-5xl font-bold">About Our Library</h1>
                        <p class="text-lg text-gray-600 dark:text-gray-300">
                            A modern approach to managing and sharing books
                        </p>
                    </div>

                    <!-- About Content -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                        <!-- Left Column -->
                        <div class="space-y-6">
                            <div>
                                <h2 class="text-2xl font-bold mb-3">Our Mission</h2>
                                <p class="text-gray-700 dark:text-gray-300 leading-relaxed">
                                    We believe in the power of knowledge and literature. Our Library Book Borrowing System 
                                    makes it easy for anyone to discover, borrow, and manage books. We're committed to promoting 
                                    literacy and making quality literature accessible to everyone.
                                </p>
                            </div>
                            <div>
                                <h2 class="text-2xl font-bold mb-3">What We Offer</h2>
                                <ul class="space-y-2 text-gray-700 dark:text-gray-300">
                                    <li class="flex gap-2">
                                        <span>✓</span>
                                        <span>Comprehensive book catalog management</span>
                                    </li>
                                    <li class="flex gap-2">
                                        <span>✓</span>
                                        <span>Easy borrowing and returning system</span>
                                    </li>
                                    <li class="flex gap-2">
                                        <span>✓</span>
                                        <span>User-friendly interface</span>
                                    </li>
                                    <li class="flex gap-2">
                                        <span>✓</span>
                                        <span>Track borrowing history</span>
                                    </li>
                                </ul>
                            </div>
                        </div>

                        <!-- Right Column -->
                        <div class="space-y-6">
                            <div>
                                <h2 class="text-2xl font-bold mb-3">Why Choose Us</h2>
                                <p class="text-gray-700 dark:text-gray-300 leading-relaxed">
                                    Built with modern technology, our platform is secure, reliable, and easy to use. 
                                    Whether you're a reader looking for your next great book or a librarian managing a collection, 
                                    we have the tools you need.
                                </p>
                            </div>
                            <div>
                                <h2 class="text-2xl font-bold mb-3">Get Started</h2>
                                <p class="text-gray-700 dark:text-gray-300 mb-4">
                                    Ready to explore our library? Create an account and start borrowing books today!
                                </p>
                                <Link href="/register">
                                    <SecondaryButton>Register Now</SecondaryButton>
                                </Link>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Footer -->
                <footer class="py-8 border-t border-gray-200 dark:border-gray-700 mt-12 text-center text-sm text-gray-600 dark:text-gray-300">
                    © 2026 Library Book Borrowing System. All rights reserved.
                </footer>
            </div>
        </div>
    </div>
</template>
