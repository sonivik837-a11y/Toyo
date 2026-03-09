<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ModernShop | Minimalist Gear</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 text-gray-900 font-sans">

    <nav class="bg-white shadow-sm sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <div class="text-2xl font-bold tracking-tight text-indigo-600">MODERNSHOP</div>
                <div class="hidden md:flex space-x-8">
                    <a href="#" class="hover:text-indigo-500">New Arrivals</a>
                    <a href="#" class="hover:text-indigo-500">Electronics</a>
                    <a href="#" class="hover:text-indigo-500">Lifestyle</a>
                </div>
                <div class="flex items-center space-x-4">
                    <button class="p-2 hover:bg-gray-100 rounded-full">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
                        </svg>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <header class="relative bg-indigo-900 py-24 px-6 text-center text-white">
        <h1 class="text-4xl md:text-6xl font-extrabold mb-4">Elevate Your Everyday.</h1>
        <p class="text-lg text-indigo-100 mb-8">Premium essentials delivered to your door.</p>
        <a href="#products" class="bg-white text-indigo-900 px-8 py-3 rounded-md font-semibold hover:bg-indigo-50 transition">Shop Collection</a>
    </header>

    <main id="products" class="max-w-7xl mx-auto py-12 px-4 sm:px-6 lg:px-8">
        <h2 class="text-2xl font-bold mb-8">Featured Products</h2>
        
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="group relative bg-white border rounded-xl overflow-hidden hover:shadow-lg transition">
                <div class="aspect-square bg-gray-200 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=500&q=80" alt="Headphones" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                </div>
                <div class="p-4">
                    <h3 class="text-lg font-medium">Studio Headphones</h3>
                    <p class="text-gray-500 text-sm">Noise Cancelling</p>
                    <div class="mt-4 flex justify-between items-center">
                        <span class="text-xl font-bold">$299.00</span>
                        <button class="bg-indigo-600 text-white px-4 py-2 rounded text-sm hover:bg-indigo-700">Add to Cart</button>
                    </div>
                </div>
            </div>

            <div class="group relative bg-white border rounded-xl overflow-hidden hover:shadow-lg transition">
                <div class="aspect-square bg-gray-200 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?auto=format&fit=crop&w=500&q=80" alt="Watch" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                </div>
                <div class="p-4">
                    <h3 class="text-lg font-medium">Minimalist Watch</h3>
                    <p class="text-gray-500 text-sm">Quartz Movement</p>
                    <div class="mt-4 flex justify-between items-center">
                        <span class="text-xl font-bold">$150.00</span>
                        <button class="bg-indigo-600 text-white px-4 py-2 rounded text-sm hover:bg-indigo-700">Add to Cart</button>
                    </div>
                </div>
            </div>

            <div class="group relative bg-white border rounded-xl overflow-hidden hover:shadow-lg transition">
                <div class="aspect-square bg-gray-200 overflow-hidden">
                    <img src="https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f?auto=format&fit=crop&w=500&q=80" alt="Camera" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                </div>
                <div class="p-4">
                    <h3 class="text-lg font-medium">Vintage Camera</h3>
                    <p class="text-gray-500 text-sm">35mm Film</p>
                    <div class="mt-4 flex justify-between items-center">
                        <span class="text-xl font-bold">$89.00</span>
                        <button class="bg-indigo-600 text-white px-4 py-2 rounded text-sm hover:bg-indigo-700">Add to Cart</button>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <footer class="bg-gray-900 text-gray-400 py-12 px-4 border-t border-gray-800">
        <div class="max-w-7xl mx-auto grid grid-cols-2 md:grid-cols-4 gap-8">
            <div>
                <h4 class="text-white font-bold mb-4">Shop</h4>
                <ul class="space-y-2 text-sm">
                    <li><a href="#" class="hover:text-white">All Products</a></li>
                    <li><a href="#" class="hover:text-white">Discount</a></li>
                </ul>
            </div>
            <div>
                <h4 class="text-white font-bold mb-4">Support</h4>
                <ul class="space-y-2 text-sm">
                    <li><a href="#" class="hover:text-white">Shipping</a></li>
                    <li><a href="#" class="hover:text-white">Returns</a></li>
                </ul>
            </div>
        </div>
        <div class="mt-12 text-center text-xs border-t border-gray-800 pt-8">
            &copy; 2026 MODERNSHOP Inc. All rights reserved.
        </div>
    </footer>

</body>
</html>
