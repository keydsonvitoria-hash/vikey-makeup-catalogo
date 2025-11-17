<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Catálogo Vikey Makeup</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f9f3f7;
            color: #333;
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }
        
        header {
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
            color: white;
            padding: 30px 0;
            text-align: center;
            border-radius: 0 0 20px 20px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            margin-bottom: 30px;
        }
        
        .logo {
            font-size: 2.5rem;
            font-weight: bold;
            margin-bottom: 10px;
        }
        
        .tagline {
            font-size: 1.2rem;
            opacity: 0.9;
        }
        
        .controls {
            background-color: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.05);
            margin-bottom: 30px;
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            align-items: center;
        }
        
        .product-form {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            flex-grow: 1;
        }
        
        input, select, textarea {
            padding: 10px;
            border: 1px solid #e1e1e1;
            border-radius: 5px;
            font-size: 1rem;
        }
        
        button {
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: bold;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        
        .btn-edit {
            background: linear-gradient(135deg, #a1c4fd 0%, #c2e9fb 100%);
        }
        
        .btn-delete {
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);
        }
        
        .catalog {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 25px;
        }
        
        .product-card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 8px rgba(0,0,0,0.05);
            transition: transform 0.3s, box-shadow 0.3s;
        }
        
        .product-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 16px rgba(0,0,0,0.1);
        }
        
        .product-image {
            height: 200px;
            background-color: #f8f8f8;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #aaa;
            font-size: 0.9rem;
        }
        
        .product-info {
            padding: 20px;
        }
        
        .product-name {
            font-size: 1.2rem;
            font-weight: bold;
            margin-bottom: 10px;
            color: #333;
        }
        
        .product-description {
            color: #666;
            margin-bottom: 15px;
            font-size: 0.9rem;
        }
        
        .product-price {
            font-size: 1.3rem;
            font-weight: bold;
            color: #ff6b8b;
            margin-bottom: 15px;
        }
        
        .product-category {
            display: inline-block;
            background-color: #f0f0f0;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
            color: #666;
            margin-bottom: 15px;
        }
        
        .product-actions {
            display: flex;
            gap: 10px;
        }
        
        .empty-state {
            grid-column: 1 / -1;
            text-align: center;
            padding: 40px;
            color: #888;
        }
        
        .filter-controls {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }
        
        @media (max-width: 768px) {
            .product-form {
                grid-template-columns: 1fr;
            }
            
            .catalog {
                grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            }
        }
        
        @media (max-width: 480px) {
            .catalog {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="logo">Vikey Makeup</div>
            <div class="tagline">Seu cantinho de beleza e autoestima!</div>
        </div>
    </header>
    
    <div class="container">
        <div class="controls">
            <div class="product-form">
                <input type="text" id="productName" placeholder="Nome do produto">
                <input type="number" id="productPrice" placeholder="Preço (R$)" min="10" step="0.01">
                <select id="productCategory">
                    <option value="">Selecione a categoria</option>
                    <option value="Maquiagem">Maquiagem</option>
                    <option value="Acessórios">Acessórios</option>
                    <option value="Cuidados com a Pele">Cuidados com a Pele</option>
                    <option value="Kits">Kits</option>
                </select>
                <input type="text" id="productImage" placeholder="URL da imagem (opcional)">
                <textarea id="productDescription" placeholder="Descrição do produto" rows="2" style="grid-column: 1 / -1;"></textarea>
            </div>
            <button id="addProduct">Adicionar Produto</button>
        </div>
        
        <div class="filter-controls">
            <input type="text" id="searchProduct" placeholder="Buscar produto...">
            <select id="filterCategory">
                <option value="">Todas as categorias</option>
                <option value="Maquiagem">Maquiagem</option>
                <option value="Acessórios">Acessórios</option>
                <option value="Cuidados com a Pele">Cuidados com a Pele</option>
                <option value="Kits">Kits</option>
            </select>
            <button id="clearFilters">Limpar Filtros</button>
        </div>
        
        <div class="catalog" id="productCatalog">
            <!-- Produtos serão inseridos aqui dinamicamente -->
            <div class="empty-state" id="emptyState">
                Nenhum produto cadastrado. Adicione seu primeiro produto acima!
            </div>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Elementos do DOM
            const productCatalog = document.getElementById('productCatalog');
            const emptyState = document.getElementById('emptyState');
            const addProductBtn = document.getElementById('addProduct');
            const searchProduct = document.getElementById('searchProduct');
            const filterCategory = document.getElementById('filterCategory');
            const clearFiltersBtn = document.getElementById('clearFilters');
            
            // Produtos de exemplo
            let products = [
                {
                    id: 1,
                    name: "Batom Líquido Matte",
                    price: 15.90,
                    category: "Maquiagem",
                    description: "Batom líquido de longa duração com acabamento matte. Disponível em 8 cores.",
                    image: ""
                },
                {
                    id: 2,
                    name: "Paleta de Sombras",
                    price: 24.90,
                    category: "Maquiagem",
                    description: "Paleta com 12 cores neutras e pigmentadas. Perfeita para looks do dia a noite.",
                    image: ""
                },
                {
                    id: 3,
                    name: "Kit de Pincéis",
                    price: 32.50,
                    category: "Acessórios",
                    description: "Kit com 5 pincéis profissionais para aplicação de maquiagem.",
                    image: ""
                },
                {
                    id: 4,
                    name: "Gloss Labial",
                    price: 12.00,
                    category: "Maquiagem",
                    description: "Gloss labial com brilho intenso e textura não pegajosa.",
                    image: ""
                }
            ];
            
            let editingProductId = null;
            
            // Função para exibir produtos
            function displayProducts(productsToDisplay = products) {
                productCatalog.innerHTML = '';
                
                if (productsToDisplay.length === 0) {
                    productCatalog.appendChild(emptyState);
                    emptyState.style.display = 'block';
                    return;
                }
                
                emptyState.style.display = 'none';
                
                productsToDisplay.forEach(product => {
                    const productCard = document.createElement('div');
                    productCard.className = 'product-card';
                    productCard.innerHTML = `
                        <div class="product-image">
                            ${product.image ? 
                                `<img src="${product.image}" alt="${product.name}" style="width:100%;height:100%;object-fit:cover;">` : 
                                'Imagem do Produto'}
                        </div>
                        <div class="product-info">
                            <div class="product-name">${product.name}</div>
                            <div class="product-description">${product.description}</div>
                            <div class="product-price">R$ ${product.price.toFixed(2)}</div>
                            <div class="product-category">${product.category}</div>
                            <div class="product-actions">
                                <button class="btn-edit" data-id="${product.id}">Editar</button>
                                <button class="btn-delete" data-id="${product.id}">Excluir</button>
                            </div>
                        </div>
                    `;
                    productCatalog.appendChild(productCard);
                });
                
                // Adicionar event listeners para os botões
                document.querySelectorAll('.btn-edit').forEach(btn => {
                    btn.addEventListener('click', function() {
                        const productId = parseInt(this.getAttribute('data-id'));
                        editProduct(productId);
                    });
                });
                
                document.querySelectorAll('.btn-delete').forEach(btn => {
                    btn.addEventListener('click', function() {
                        const productId = parseInt(this.getAttribute('data-id'));
                        deleteProduct(productId);
                    });
                });
            }
            
            // Função para adicionar produto
            function addProduct() {
                const name = document.getElementById('productName').value.trim();
                const price = parseFloat(document.getElementById('productPrice').value);
                const category = document.getElementById('productCategory').value;
                const description = document.getElementById('productDescription').value.trim();
                const image = document.getElementById('productImage').value.trim();
                
                if (!name || !price || !category || !description) {
                    alert('Por favor, preencha todos os campos obrigatórios!');
                    return;
                }
                
                if (price < 10) {
                    alert('Os produtos devem custar a partir de R$ 10,00!');
                    return;
                }
                
                if (editingProductId !== null) {
                    // Atualizar produto existente
                    const productIndex = products.findIndex(p => p.id === editingProductId);
                    if (productIndex !== -1) {
                        products[productIndex] = {
                            id: editingProductId,
                            name,
                            price,
                            category,
                            description,
                            image
                        };
                    }
                    editingProductId = null;
                    addProductBtn.textContent = 'Adicionar Produto';
                } else {
                    // Adicionar novo produto
                    const newId = products.length > 0 ? Math.max(...products.map(p => p.id)) + 1 : 1;
                    products.push({
                        id: newId,
                        name,
                        price,
                        category,
                        description,
                        image
                    });
                }
                
                // Limpar formulário
                document.getElementById('productName').value = '';
                document.getElementById('productPrice').value = '';
                document.getElementById('productCategory').value = '';
                document.getElementById('productDescription').value = '';
                document.getElementById('productImage').value = '';
                
                displayProducts();
                applyFilters();
            }
            
            // Função para editar produto
            function editProduct(productId) {
                const product = products.find(p => p.id === productId);
                if (product) {
                    document.getElementById('productName').value = product.name;
                    document.getElementById('productPrice').value = product.price;
                    document.getElementById('productCategory').value = product.category;
                    document.getElementById('productDescription').value = product.description;
                    document.getElementById('productImage').value = product.image;
                    
                    editingProductId = productId;
                    addProductBtn.textContent = 'Atualizar Produto';
                    
                    // Scroll para o formulário
                    document.querySelector('.controls').scrollIntoView({ behavior: 'smooth' });
                }
            }
            
            // Função para excluir produto
            function deleteProduct(productId) {
                if (confirm('Tem certeza que deseja excluir este produto?')) {
                    products = products.filter(p => p.id !== productId);
                    displayProducts();
                    applyFilters();
                }
            }
            
            // Função para aplicar filtros
            function applyFilters() {
                const searchTerm = searchProduct.value.toLowerCase();
                const categoryFilter = filterCategory.value;
                
                let filteredProducts = products;
                
                if (searchTerm) {
                    filteredProducts = filteredProducts.filter(product => 
                        product.name.toLowerCase().includes(searchTerm) || 
                        product.description.toLowerCase().includes(searchTerm)
                    );
                }
                
                if (categoryFilter) {
                    filteredProducts = filteredProducts.filter(product => 
                        product.category === categoryFilter
                    );
                }
                
                displayProducts(filteredProducts);
            }
            
            // Event Listeners
            addProductBtn.addEventListener('click', addProduct);
            searchProduct.addEventListener('input', applyFilters);
            filterCategory.addEventListener('change', applyFilters);
            clearFiltersBtn.addEventListener('click', function() {
                searchProduct.value = '';
                filterCategory.value = '';
                applyFilters();
            });
            
            // Inicializar catálogo
            displayProducts();
        });
    </script>
</body>
</html>
