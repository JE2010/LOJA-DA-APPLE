<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Apple Store - Loja Online</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-white text-gray-900">

  <!-- Header -->
  <header class="flex justify-between items-center p-6 shadow-md">
    <h1 class="text-2xl font-bold"> Apple Store</h1>
    <nav>
      <ul class="flex gap-6">
        <li><a href="#" class="hover:text-gray-500">Home</a></li>
        <li><a href="#" class="hover:text-gray-500">Produtos</a></li>
        <li><a href="#" class="hover:text-gray-500">Carrinho</a></li>
        <li><a href="#" class="hover:text-gray-500">Contato</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero -->
  <section class="text-center py-16 bg-gray-100">
    <h2 class="text-4xl font-bold mb-4">O melhor da Apple em um só lugar</h2>
    <p class="text-lg text-gray-600 mb-6">iPhone, iPad, MacBook e muito mais</p>
    <a href="#produtos" class="bg-black text-white px-6 py-3 rounded-lg hover:bg-gray-800">Ver Produtos</a>
  </section>

  <!-- Produtos -->
  <section id="produtos" class="p-10 grid grid-cols-1 md:grid-cols-3 gap-8">
    <!-- Produto -->
    <div class="shadow-lg rounded-2xl p-6 text-center">
      <img src="https://store.storeimages.cdn-apple.com/4982/as-images.apple.com/is/iphone-14-pro-max-deeppurple" alt="iPhone" class="w-full rounded-lg mb-4">
      <h3 class="text-xl font-semibold">iPhone 14 Pro Max</h3>
      <p class="text-gray-600">256GB - Roxo Profundo</p>
      <p class="text-2xl font-bold mt-2">R$ 9.499,00</p>
      <button class="mt-4 bg-black text-white px-6 py-2 rounded-lg hover:bg-gray-800">Adicionar ao Carrinho</button>
    </div>

    <!-- Produto -->
    <div class="shadow-lg rounded-2xl p-6 text-center">
      <img src="https://store.storeimages.cdn-apple.com/4982/as-images.apple.com/is/macbook-pro-14" alt="MacBook" class="w-full rounded-lg mb-4">
      <h3 class="text-xl font-semibold">MacBook Pro 14"</h3>
      <p class="text-gray-600">M2 Pro - 16GB RAM</p>
      <p class="text-2xl font-bold mt-2">R$ 14.999,00</p>
      <button class="mt-4 bg-black text-white px-6 py-2 rounded-lg hover:bg-gray-800">Adicionar ao Carrinho</button>
    </div>

    <!-- Produto -->
    <div class="shadow-lg rounded-2xl p-6 text-center">
      <img src="https://store.storeimages.cdn-apple.com/4982/as-images.apple.com/is/airpods-pro-2nd-gen" alt="AirPods" class="w-full rounded-lg mb-4">
      <h3 class="text-xl font-semibold">AirPods Pro (2ª geração)</h3>
      <p class="text-gray-600">Cancelamento de ruído ativo</p>
      <p class="text-2xl font-bold mt-2">R$ 2.599,00</p>
      <button class="mt-4 bg-black text-white px-6 py-2 rounded-lg hover:bg-gray-800">Adicionar ao Carrinho</button>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-gray-900 text-white text-center p-6 mt-10">
    <p>&copy; 2025 Apple Store - Todos os direitos reservados.</p>
  </footer>

</body>
</html>