# My-Site
Traditional Rice Beers of Assam
```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sacred Brews of the Brahmaputra | Traditional Rice Beers of Assam</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cormorant Garamond (Serif Display) & Plus Jakarta Sans (Clean Sans) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,500;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'system-ui', 'sans-serif'],
                    },
                    colors: {
                        parchment: '#FAF6EE',
                        parchmentDark: '#F1E8D7',
                        terracotta: '#9E472A',
                        terracottaDark: '#7A331C',
                        forest: '#1C352D',
                        forestLight: '#284B40',
                        honey: '#D49A3A',
                        honeyLight: '#E8B968',
                        ash: '#2C2825',
                        bamboo: '#C9B180',
                        gamosaRed: '#B91C1C',
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom styles for subtle textures, handloom borders, and modal transitions */
        body {
            background-color: #FAF6EE;
            color: #2C2825;
            overflow-x: hidden;
        }

        /* Assamese Gamosa & Mising Handloom inspired geometric pattern strip */
        .gamosa-border {
            height: 14px;
            width: 100%;
            background-color: #FAF6EE;
            background-image: url("data:image/svg+xml,%3Csvg width='40' height='14' viewBox='0 0 40 14' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0 2h40M0 12h40' stroke='%23B91C1C' stroke-width='1.5'/%3E%3Cpolygon points='10,3 14,7 10,11 6,7' fill='%23B91C1C'/%3E%3Cpolygon points='30,3 34,7 30,11 26,7' fill='none' stroke='%239E472A' stroke-width='1.2'/%3E%3Ccircle cx='20' cy='7' r='1.5' fill='%23D49A3A'/%3E%3C/svg%3E");
            background-repeat: repeat-x;
        }

        .gamosa-border-dark {
            height: 14px;
            width: 100%;
            background-color: #1C352D;
            background-image: url("data:image/svg+xml,%3Csvg width='40' height='14' viewBox='0 0 40 14' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0 2h40M0 12h40' stroke='%23D49A3A' stroke-width='1.2' stroke-opacity='0.6'/%3E%3Cpolygon points='10,3 14,7 10,11 6,7' fill='%23B91C1C'/%3E%3Cpolygon points='30,3 34,7 30,11 26,7' fill='none' stroke='%23D49A3A' stroke-width='1.2'/%3E%3Ccircle cx='20' cy='7' r='1.5' fill='%23FAF6EE'/%3E%3C/svg%3E");
            background-repeat: repeat-x;
        }

        /* Subtle grain overlay for heritage paper feel */
        .paper-texture {
            background-image: radial-gradient(rgba(44, 40, 37, 0.04) 1px, transparent 0);
            background-size: 24px 24px;
        }

        /* Card hover elevation */
        .brew-card {
            transition: transform 0.3s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.3s ease;
        }
        .brew-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 20px 35px -10px rgba(28, 53, 45, 0.14);
        }

        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #F1E8D7;
        }
        ::-webkit-scrollbar-thumb {
            background: #9E472A;
            border-radius: 4px;
        }
    </style>
</head>
<body class="font-sans antialiased selection:bg-terracotta selection:text-parchment paper-texture">

    <!-- ==================== 1. NAVIGATION BAR ==================== -->
    <header class="sticky top-0 z-40 bg-parchment/95 backdrop-blur-md border-b border-bamboo/40 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20">
                <!-- Brand / Logo -->
                <a href="#" class="flex items-center gap-3 group">
                    <div class="w-10 h-10 rounded-full bg-forest flex items-center justify-center text-honey shadow-inner group-hover:scale-105 transition-transform">
                        <!-- Stylized Earthen Koloh & Rice Stalk Icon -->
                        <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M9 3h6l-1 3c3 1.5 5 4.5 5 8 0 4.5-3.5 7-7 7s-7-2.5-7-7c0-3.5 2-6.5 5-8L9 3z"/>
                            <path d="M12 10v6M9.5 13c1.5 0 2.5-1 2.5-2.5M14.5 14c-1.5 0-2.5-1-2.5-2.5"/>
                        </svg>
                    </div>
                    <div>
                        <span class="font-serif text-xl sm:text-2xl font-bold tracking-tight text-forest block leading-none">Brahmaputra Brews</span>
                        <span class="text-[11px] uppercase tracking-widest text-terracotta font-semibold">Ethnobotanical Archive</span>
                    </div>
                </a>

                <!-- Desktop Navigation Links -->
                <nav class="hidden md:flex items-center space-x-7 text-sm font-medium text-ash/90">
                    <a href="#heritage" class="hover:text-terracotta transition-colors">Heritage</a>
                    <a href="#brews" class="hover:text-terracotta transition-colors">Brews by Community</a>
                    <a href="#craft" class="hover:text-terracotta transition-colors">Brewing Craft</a>
                    <a href="#tasting" class="hover:text-terracotta transition-colors">Tasting Matrix</a>
                    <a href="#etiquette" class="hover:text-terracotta transition-colors">Cultural Etiquette</a>
                </nav>

                <!-- 21+ Badge & Mobile Menu Button -->
                <div class="flex items-center gap-3">
                    <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-forest/10 text-forest border border-forest/20" title="Dedicated to documenting indigenous fermentation heritage for adult audiences">
                        <span class="w-2 h-2 rounded-full bg-terracotta animate-pulse"></span>
                        21+ Cultural Archive
                    </span>
                    
                    <button id="mobile-menu-btn" aria-label="Toggle Menu" class="md:hidden p-2 rounded-lg text-forest hover:bg-parchmentDark transition-colors">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Dropdown Navigation -->
        <div id="mobile-menu" class="hidden md:hidden bg-parchment border-b border-bamboo/40 px-4 pt-2 pb-5 space-y-2 shadow-lg">
            <a href="#heritage" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-ash hover:bg-parchmentDark hover:text-terracotta">Heritage</a>
            <a href="#brews" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-ash hover:bg-parchmentDark hover:text-terracotta">Brews by Community</a>
            <a href="#craft" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-ash hover:bg-parchmentDark hover:text-terracotta">Brewing Craft</a>
            <a href="#tasting" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-ash hover:bg-parchmentDark hover:text-terracotta">Tasting Matrix</a>
            <a href="#etiquette" class="mobile-nav-link block px-3 py-2.5 rounded-lg text-base font-medium text-ash hover:bg-parchmentDark hover:text-terracotta">Cultural Etiquette</a>
        </div>
        <div class="gamosa-border"></div>
    </header>

    <!-- ==================== 2. HERO SECTION ==================== -->
    <section id="heritage" class="relative bg-forest text-parchment overflow-hidden">
        <!-- Decorative Background Elements (SVG Woven Motifs & Radial Glow) -->
        <div class="absolute inset-0 opacity-15 pointer-events-none">
            <svg class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
                <defs>
                    <pattern id="assam-weave" width="80" height="80" patternUnits="userSpaceOnUse">
                        <path d="M40 0L80 40L40 80L0 40Z" fill="none" stroke="#D49A3A" stroke-width="1"/>
                        <path d="M40 15L65 40L40 65L15 40Z" fill="none" stroke="#FAF6EE" stroke-width="0.7"/>
                        <circle cx="40" cy="40" r="4" fill="#D49A3A"/>
                    </pattern>
                </defs>
                <rect width="100%" height="100%" fill="url(#assam-weave)"/>
            </svg>
        </div>
        <div class="absolute -top-24 -right-24 w-96 h-96 bg-honey/15 rounded-full blur-3xl pointer-events-none"></div>
        <div class="absolute -bottom-32 -left-24 w-96 h-96 bg-terracotta/25 rounded-full blur-3xl pointer-events-none"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-24 lg:py-28">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                <!-- Left Column: Narrative -->
                <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
                    <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-honey/15 border border-honey/30 text-honeyLight text-xs sm:text-sm font-medium tracking-wide">
                        <span>🌾 Living Ethnobotanical Heritage of Northeast India</span>
                    </div>
                    
                    <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold leading-[1.12] tracking-tight text-parchment">
                        Sacred Brews of the <span class="text-honey italic">Brahmaputra</span>: Traditional Rice Beers of Assam
                    </h1>
                    
                    <p class="text-base sm:text-lg text-parchment/85 max-w-2xl mx-auto lg:mx-0 leading-relaxed">
                        Across the lush floodplains and misty foothills of Assam, indigenous women preserve centuries-old fermentation alchemy. Using heirloom glutinous rice, forest botanicals, and earthen terracotta vessels, every community crafts a living elixir of hospitality, ritual, and seasonal harvest.
                    </p>

                    <!-- CTA Buttons -->
                    <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                        <a href="#brews" class="w-full sm:w-auto px-7 py-3.5 rounded-xl bg-honey hover:bg-honeyLight text-forest font-bold text-sm sm:text-base shadow-lg shadow-black/20 transition-all flex items-center justify-center gap-2">
                            <span>Explore Indigenous Brews</span>
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <a href="#craft" class="w-full sm:w-auto px-7 py-3.5 rounded-xl bg-parchment/10 hover:bg-parchment/20 text-parchment border border-parchment/30 font-semibold text-sm sm:text-base transition-all flex items-center justify-center gap-2">
                            <span>Discover the Brewing Craft</span>
                        </a>
                    </div>

                    <!-- Quick Heritage Pillars -->
                    <div class="grid grid-cols-3 gap-4 pt-6 border-t border-parchment/15 text-left">
                        <div>
                            <p class="font-serif text-2xl sm:text-3xl font-bold text-honey">4+</p>
                            <p class="text-xs sm:text-sm text-parchment/75">Major Traditions</p>
                        </div>
                        <div>
                            <p class="font-serif text-2xl sm:text-3xl font-bold text-honey">30+</p>
                            <p class="text-xs sm:text-sm text-parchment/75">Medicinal Forest Herbs</p>
                        </div>
                        <div>
                            <p class="font-serif text-2xl sm:text-3xl font-bold text-honey">GI Tag</p>
                            <p class="text-xs sm:text-sm text-parchment/75">Dimasa Judima Heritage</p>
                        </div>
                    </div>
                </div>

                <!-- Right Column: Custom Illustrative Heritage Emblem -->
                <div class="lg:col-span-5 flex justify-center">
                    <div class="relative w-full max-w-md aspect-square rounded-3xl bg-forestLight/60 border border-honey/30 p-6 sm:p-8 shadow-2xl flex flex-col items-center justify-center backdrop-blur-sm">
                        <!-- Custom SVG Tableau: Earthen Koloh, Bamboo Chunga, Brass Bati & Rice Stalks -->
                        <svg viewBox="0 0 320 300" class="w-full h-auto drop-shadow-xl" xmlns="http://www.w3.org/2000/svg">
                            <!-- Halo Sun / Moon -->
                            <circle cx="160" cy="145" r="105" fill="#D49A3A" fill-opacity="0.12" stroke="#D49A3A" stroke-width="1" stroke-dasharray="4 4"/>
                            <circle cx="160" cy="145" r="82" fill="#9E472A" fill-opacity="0.18"/>

                            <!-- Golden Rice Stalks Left & Right -->
                            <g stroke="#E8B968" stroke-width="2" fill="none" stroke-linecap="round">
                                <path d="M85 245 Q60 170 75 95"/>
                                <ellipse cx="69" cy="110" rx="4" ry="8" transform="rotate(-20 69 110)" fill="#D49A3A"/>
                                <ellipse cx="81" cy="122" rx="4" ry="8" transform="rotate(20 81 122)" fill="#D49A3A"/>
                                <ellipse cx="66" cy="136" rx="4" ry="8" transform="rotate(-25 66 136)" fill="#D49A3A"/>
                                <ellipse cx="79" cy="148" rx="4" ry="8" transform="rotate(15 79 148)" fill="#D49A3A"/>
                                
                                <path d="M235 245 Q260 170 245 95"/>
                                <ellipse cx="251" cy="110" rx="4" ry="8" transform="rotate(20 251 110)" fill="#D49A3A"/>
                                <ellipse cx="239" cy="122" rx="4" ry="8" transform="rotate(-20 239 122)" fill="#D49A3A"/>
                                <ellipse cx="254" cy="136" rx="4" ry="8" transform="rotate(25 254 136)" fill="#D49A3A"/>
                                <ellipse cx="241" cy="148" rx="4" ry="8" transform="rotate(-15 241 148)" fill="#D49A3A"/>
                            </g>

                            <!-- Bamboo Chunga (Tall Cylinder on Left) -->
                            <g transform="translate(88, 130)">
                                <rect x="0" y="15" width="34" height="95" rx="4" fill="#C9B180" stroke="#7A5C2E" stroke-width="2"/>
                                <line x1="0" y1="45" x2="34" y2="45" stroke="#7A5C2E" stroke-width="3"/>
                                <line x1="0" y1="80" x2="34" y2="80" stroke="#7A5C2E" stroke-width="3"/>
                                <!-- Frothy brew inside top -->
                                <ellipse cx="17" cy="15" rx="17" ry="5" fill="#FAF6EE" stroke="#7A5C2E" stroke-width="1.5"/>
                            </g>

                            <!-- Central Terracotta Koloh (Earthen Fermentation Pot) -->
                            <g transform="translate(115, 105)">
                                <!-- Neck & Rim -->
                                <path d="M32 18 L58 18 L54 36 L36 36 Z" fill="#9E472A" stroke="#5C2310" stroke-width="2"/>
                                <ellipse cx="45" cy="18" rx="15" ry="4.5" fill="#B85635" stroke="#5C2310" stroke-width="2"/>
                                <!-- Banana Leaf Tie -->
                                <path d="M34 32 Q45 36 56 32" stroke="#4D7C5B" stroke-width="4" fill="none"/>
                                <!-- Round Belly -->
                                <path d="M36 36 C8 48 4 95 25 125 C34 137 56 137 65 125 C86 95 82 48 54 36 Z" fill="#9E472A" stroke="#5C2310" stroke-width="2"/>
                                <!-- Terracotta Geometric Band -->
                                <path d="M12 78 Q45 88 78 78" stroke="#E8B968" stroke-width="2" fill="none" stroke-dasharray="5 4"/>
                                <path d="M10 85 Q45 95 80 85" stroke="#FAF6EE" stroke-width="1.2" fill="none" stroke-opacity="0.6"/>
                            </g>

                            <!-- Brass Bati / Bowl on Right -->
                            <g transform="translate(192, 195)">
                                <path d="M4 12 C4 32 14 42 26 42 C38 42 48 32 48 12 Z" fill="#D49A3A" stroke="#7A5314" stroke-width="2"/>
                                <ellipse cx="26" cy="12" rx="22" ry="5" fill="#FAF6EE" stroke="#7A5314" stroke-width="1.5"/>
                                <rect x="17" y="42" width="18" height="4" rx="1" fill="#B37D24"/>
                            </g>

                            <!-- Ground Shadow -->
                            <ellipse cx="160" cy="248" rx="105" ry="8" fill="#10211B" fill-opacity="0.6"/>
                        </svg>
                        <p class="text-center font-serif italic text-parchment/90 text-sm sm:text-base mt-2">
                            "From earthen <span class="text-honey">koloh</span> to bamboo <span class="text-honey">chunga</span> — sacred fermentation passed from mother to daughter."
                        </p>
                    </div>
                </div>
            </div>
        </div>
        <div class="gamosa-border-dark"></div>
    </section>

    <!-- ==================== 3. INTERACTIVE COMMUNITY & BREW SHOWCASE ==================== -->
    <section id="brews" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto space-y-4 mb-12">
            <span class="text-xs font-bold uppercase tracking-widest text-terracotta">Communities & Regional Varieties</span>
            <h2 class="font-serif text-3xl sm:text-5xl font-bold text-forest">Sacred Brews Across Assam's Communities</h2>
            <p class="text-ash/80 text-sm sm:text-base leading-relaxed">
                Each indigenous group in Assam possesses its own distinct starter cake, rice cultivar, and filtration technique. Select a community below or click any brew card to explore its ethnobotanical profile.
            </p>
        </div>

        <!-- Community Filter Tabs -->
        <div id="filter-tabs" class="flex flex-wrap items-center justify-center gap-2 sm:gap-3 mb-12" role="tablist" aria-label="Filter brews by community">
            <button data-filter="all" class="filter-btn active px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-forest text-parchment shadow-md">
                All Communities (7)
            </button>
            <button data-filter="mising" class="filter-btn px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-parchmentDark text-ash hover:bg-bamboo/40">
                Mising
            </button>
            <button data-filter="assamese" class="filter-btn px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-parchmentDark text-ash hover:bg-bamboo/40">
                Assamese / Ahom
            </button>
            <button data-filter="boro" class="filter-btn px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-parchmentDark text-ash hover:bg-bamboo/40">
                Boro (Bodo)
            </button>
            <button data-filter="kachari" class="filter-btn px-5 py-2.5 rounded-full text-xs sm:text-sm font-semibold transition-all bg-parchmentDark text-ash hover:bg-bamboo/40">
                Kachari (Dimasa & Sonowal)
            </button>
        </div>

        <!-- Brew Cards Grid -->
        <div id="brew-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-7">
            <!-- Cards are dynamically rendered via JavaScript for rich interactivity & modal binding -->
        </div>
    </section>

    <!-- ==================== 4. INTERACTIVE BREWING CRAFT EXPLORER ==================== -->
    <section id="craft" class="py-16 sm:py-24 bg-parchmentDark/70 border-y border-bamboo/40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-4 mb-12">
                <span class="text-xs font-bold uppercase tracking-widest text-terracotta">Ethnobotanical Alchemy</span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-forest">The 5 Stages of Traditional Brewing</h2>
                <p class="text-ash/80 text-sm sm:text-base">
                    Unlike industrial brewing, Assamese rice beer relies on symbiotic wild yeasts, molds, and medicinal forest leaves harvested during auspicious lunar phases. Click each stage to inspect the craft.
                </p>
            </div>

            <!-- Interactive Step Selector Pills -->
            <div class="grid grid-cols-2 sm:grid-cols-5 gap-3 mb-8" id="craft-steps-nav">
                <!-- Populated by JS -->
            </div>

            <!-- Active Stage Detail Panel -->
            <div id="craft-stage-display" class="bg-parchment rounded-3xl border border-bamboo/60 shadow-xl p-6 sm:p-10 transition-all">
                <!-- Populated by JS -->
            </div>
        </div>
    </section>

    <!-- ==================== 5. FLAVOR PROFILE & PAIRING MATRIX ==================== -->
    <section id="tasting" class="py-16 sm:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
            <div class="space-y-3 max-w-2xl">
                <span class="text-xs font-bold uppercase tracking-widest text-terracotta">Sensory & Culinary Guide</span>
                <h2 class="font-serif text-3xl sm:text-5xl font-bold text-forest">Tasting Matrix & Culinary Pairings</h2>
                <p class="text-ash/80 text-sm sm:text-base">
                    Compare sensory notes, visual hues, starter cultures, and traditional Assamese smoked or fermented delicacies paired alongside each brew.
                </p>
            </div>
            
            <!-- Interactive Sort / Highlight Control -->
            <div class="flex items-center gap-2 bg-parchmentDark p-1.5 rounded-xl border border-bamboo/50 self-start">
                <span class="text-xs font-semibold text-ash/70 pl-2">Highlight:</span>
                <button data-highlight="all" class="matrix-highlight-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-forest text-parchment">All</button>
                <button data-highlight="sweet" class="matrix-highlight-btn px-3 py-1.5 rounded-lg text-xs font-semibold text-ash hover:bg-parchment">Sweet & Floral</button>
                <button data-highlight="smoky" class="matrix-highlight-btn px-3 py-1.5 rounded-lg text-xs font-semibold text-ash hover:bg-parchment">Smoky & Earthy</button>
            </div>
        </div>

        <!-- Responsive Comparison Table -->
        <div class="overflow-x-auto rounded-2xl border border-bamboo/60 shadow-lg bg-parchment">
            <table class="w-full text-left border-collapse min-w-[780px]">
                <thead>
                    <tr class="bg-forest text-parchment text-xs uppercase tracking-wider">
                        <th class="py-4 px-5 font-semibold">Brew & Community</th>
                        <th class="py-4 px-4 font-semibold">Color & Clarity</th>
                        <th class="py-4 px-4 font-semibold">Starter Cake</th>
                        <th class="py-4 px-4 font-semibold">Sweetness</th>
                        <th class="py-4 px-4 font-semibold">Smokiness</th>
                        <th class="py-4 px-4 font-semibold">Earthiness</th>
                        <th class="py-4 px-5 font-semibold">Traditional Culinary Pairings</th>
                    </tr>
                </thead>
                <tbody id="matrix-tbody" class="divide-y divide-bamboo/40 text-sm">
                    <!-- Populated via JS -->
                </tbody>
            </table>
        </div>
    </section>

    <!-- ==================== 6. CULTURAL ETIQUETTE & PRESERVATION FOOTER ==================== -->
    <footer id="etiquette" class="bg-forest text-parchment">
        <div class="gamosa-border-dark"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-20">
            <!-- Three Cultural Pillars -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-14 border-b border-parchment/15">
                <!-- Pillar 1: GI Tag Protection -->
                <div class="bg-forestLight/50 rounded-2xl p-6 border border-honey/25 space-y-3">
                    <div class="w-10 h-10 rounded-xl bg-honey/20 text-honey flex items-center justify-center">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
                    </div>
                    <h3 class="font-serif text-2xl font-bold text-honeyLight">Geographical Indication (GI)</h3>
                    <p class="text-sm text-parchment/80 leading-relaxed">
                        In 2021, <strong>Judima</strong> of the Dimasa Kachari community became the first traditional brew in Northeast India to receive a Geographical Indication (GI) tag—protecting indigenous intellectual property and biodiversity.
                    </p>
                </div>

                <!-- Pillar 2: Women Master Brewers -->
                <div class="bg-forestLight/50 rounded-2xl p-6 border border-honey/25 space-y-3">
                    <div class="w-10 h-10 rounded-xl bg-honey/20 text-honey flex items-center justify-center">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z"/></svg>
                    </div>
                    <h3 class="font-serif text-2xl font-bold text-honeyLight">Matriarchs of Fermentation</h3>
                    <p class="text-sm text-parchment/80 leading-relaxed">
                        Across Mising <em>Chang Ghars</em>, Boro homesteads, and Ahom households, women are the sole custodians of starter-cake botany—guarding exact ratios of wild roots, barks, and leaves passed down across generations.
                    </p>
                </div>

                <!-- Pillar 3: Sacred Hospitality & Etiquette -->
                <div class="bg-forestLight/50 rounded-2xl p-6 border border-honey/25 space-y-3">
                    <div class="w-10 h-10 rounded-xl bg-honey/20 text-honey flex items-center justify-center">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/></svg>
                    </div>
                    <h3 class="font-serif text-2xl font-bold text-honeyLight">Ritual & Respectful Etiquette</h3>
                    <p class="text-sm text-parchment/80 leading-relaxed">
                        Before drinking at festivals like <em>Ali-Aye-Ligang</em>, <em>Bwisagu</em>, or <em>Rongali Bihu</em>, a few drops are traditionally offered to earth deities and ancestors. Receive the vessel with both hands as a gesture of respect.
                    </p>
                </div>
            </div>

            <!-- Bottom Disclaimer & Copyright -->
            <div class="pt-10 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-parchment/70">
                <div class="flex items-center gap-3">
                    <span class="font-serif text-lg font-bold text-parchment">Brahmaputra Brews</span>
                    <span>•</span>
                    <span>Ethnobotanical & Cultural Documentation of Assam</span>
                </div>
                <p class="text-center sm:text-right max-w-md">
                    <strong>Cultural & Responsible Enjoyment Note:</strong> Intended for adults of legal drinking age (21+). Celebrates indigenous heritage, biodiversity conservation, and mindful appreciation.
                </p>
            </div>
        </div>
    </footer>

    <!-- ==================== BREW DETAIL MODAL ==================== -->
    <div id="brew-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 sm:p-6 bg-ash/75 backdrop-blur-sm" role="dialog" aria-modal="true" aria-labelledby="modal-title">
        <div class="relative w-full max-w-3xl max-h-[90vh] overflow-y-auto bg-parchment rounded-3xl border-2 border-bamboo shadow-2xl">
            <div class="gamosa-border rounded-t-3xl"></div>
            
            <!-- Close Button -->
            <button id="close-modal-btn" aria-label="Close modal" class="absolute top-6 right-5 w-10 h-10 rounded-full bg-parchmentDark hover:bg-terracotta hover:text-parchment text-ash flex items-center justify-center transition-colors shadow-sm">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>

            <!-- Modal Content Container -->
            <div id="modal-content" class="p-6 sm:p-10 space-y-6">
                <!-- Dynamically injected by JavaScript -->
            </div>
        </div>
    </div>

    <!-- ==================== JAVASCRIPT DATA & INTERACTIVITY ==================== -->
    <script>
        // 1. Custom SVG Vessel Illustrations
        const VESSEL_SVGS = {
            bamboo: `
                <svg viewBox="0 0 120 120" class="w-20 h-20 mx-auto" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="60" cy="60" r="52" fill="#D49A3A" fill-opacity="0.14"/>
                    <rect x="42" y="24" width="36" height="76" rx="5" fill="#C9B180" stroke="#6E5225" stroke-width="2.2"/>
                    <line x1="42" y1="48" x2="78" y2="48" stroke="#6E5225" stroke-width="3"/>
                    <line x1="42" y1="74" x2="78" y2="74" stroke="#6E5225" stroke-width="3"/>
                    <ellipse cx="60" cy="24" rx="18" ry="5" fill="#FAF6EE" stroke="#6E5225" stroke-width="2"/>
                    <path d="M46 32 Q60 36 74 32" stroke="#9E472A" stroke-width="2" fill="none"/>
                </svg>`,
            koloh: `
                <svg viewBox="0 0 120 120" class="w-20 h-20 mx-auto" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="60" cy="60" r="52" fill="#9E472A" fill-opacity="0.12"/>
                    <path d="M48 24 L72 24 L68 38 L52 38 Z" fill="#9E472A" stroke="#5C2310" stroke-width="2"/>
                    <ellipse cx="60" cy="24" rx="14" ry="4" fill="#B85635" stroke="#5C2310" stroke-width="2"/>
                    <path d="M52 38 C28 48 25 82 42 98 C50 104 70 104 78 98 C95 82 92 48 68 38 Z" fill="#9E472A" stroke="#5C2310" stroke-width="2.2"/>
                    <path d="M32 68 Q60 76 88 68" stroke="#E8B968" stroke-width="2" fill="none" stroke-dasharray="4 3"/>
                </svg>`,
            brass: `
                <svg viewBox="0 0 120 120" class="w-20 h-20 mx-auto" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="60" cy="60" r="52" fill="#D49A3A" fill-opacity="0.16"/>
                    <path d="M26 46 C26 74 40 88 60 88 C80 88 94 74 94 46 Z" fill="#D49A3A" stroke="#7A5314" stroke-width="2.2"/>
                    <ellipse cx="60" cy="46" rx="34" ry="8" fill="#F6E6BA" stroke="#7A5314" stroke-width="2"/>
                    <rect x="46" y="88" width="28" height="6" rx="2" fill="#B37D24" stroke="#7A5314" stroke-width="1.5"/>
                    <path d="M34 62 Q60 69 86 62" stroke="#7A5314" stroke-width="1.5" fill="none"/>
                </svg>`,
            gourd: `
                <svg viewBox="0 0 120 120" class="w-20 h-20 mx-auto" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="60" cy="60" r="52" fill="#1C352D" fill-opacity="0.1"/>
                    <path d="M54 20 L66 20 L64 30 C74 34 76 46 68 53 C82 60 86 82 72 95 C64 102 56 102 48 95 C34 82 38 60 52 53 C44 46 46 34 56 30 Z" fill="#C89D54" stroke="#5E4419" stroke-width="2.2"/>
                    <path d="M51 53 Q60 57 69 53" stroke="#9E472A" stroke-width="2.5" fill="none"/>
                    <ellipse cx="60" cy="20" rx="6" ry="2.5" fill="#5E4419"/>
                </svg>`
        };

        // 2. Comprehensive Dataset of Indigenous Assamese Rice Beers
        const BREWS_DATA = [
            {
                id: 'poro-apong',
                name: 'Poro Apong',
                subtitle: 'Ash-Filtered Smoky Dark Brew',
                community: 'mising',
                communityLabel: 'Mising Community',
                badge: 'Signature Ash-Filtered',
                vesselType: 'bamboo',
                servingVessel: 'Bamboo Chunga & Dried Bottle Gourd (Lau)',
                colorHue: 'Deep Amber-Mahogany / Smoky Charcoal Tint',
                colorHex: '#4A3525',
                riceVariety: 'Ahu & Sali glutinous rice mixed with roasted paddy husk ash',
                starterCake: 'Epop (crafted from ~20-30 medicinal wild herbs, jackfruit leaves, pineapple leaves, and pepper)',
                fermentationDuration: '5 to 10 days in bamboo baskets lined with banana/phrynium leaves',
                flavorNotes: 'Earthy, robustly smoky, subtly tangy with a warming herbal finish and mineral depth from paddy ash.',
                culturalSignificance: 'The centerpiece of Ali-Aye-Ligang (spring sowing festival) and Mising hospitality. Filtered slowly through a conical bamboo funnel (Tasum) layered with straw and burnt rice husk ash.',
                sweetness: 2,
                smokiness: 5,
                earthiness: 5,
                pairings: 'Khorika (bamboo-skewered smoked pork), Namsing (fermented fish), roasted river fish'
            },
            {
                id: 'nogin-apong',
                name: 'Nogin Apong',
                subtitle: 'Creamy & Refreshing Milky Brew',
                community: 'mising',
                communityLabel: 'Mising Community',
                badge: 'Velvety & Sweet-Tart',
                vesselType: 'gourd',
                servingVessel: 'Hollowed Bottle Gourd (Turi/Lau) & Brass Cup',
                colorHue: 'Creamy Ivory / Opalescent Milky White',
                colorHex: '#EFE6D5',
                riceVariety: 'Steamed Sali or Bora (glutinous) white rice without ash addition',
                starterCake: 'Epop (dried sun-cured rice flour cakes infused with local forest botanicals)',
                fermentationDuration: '3 to 5 days in warm earthen pots',
                flavorNotes: 'Creamy texture, bright sweet-tart balance, gentle lactic tang, and delicate floral rice sweetness.',
                culturalSignificance: 'Offered immediately to honored guests entering a Mising Chang Ghar (stilt house) as a symbol of purity, warmth, and kinship.',
                sweetness: 4,
                smokiness: 1,
                earthiness: 3,
                pairings: 'Steamed sticky rice cakes, Aloo Pitika with mustard oil, boiled leafy greens with ginger'
            },
            {
                id: 'xaaj-rohi',
                name: 'Xaaj / Xajpani (Rohi)',
                subtitle: 'Royal Golden Elixir of the Ahom & Assamese',
                community: 'assamese',
                communityLabel: 'Assamese / Ahom',
                badge: 'Royal Heritage Brew',
                vesselType: 'brass',
                servingVessel: 'Bell-Metal Kahi / Brass Bati',
                colorHue: 'Luminous Honey Gold (Rohi) to Warm Amber',
                colorHex: '#D49A3A',
                riceVariety: 'Bora Saul (indigenous Assam glutinous sticky rice)',
                starterCake: 'Vekuri Pitha (composed of Vekuri leaves, wild ginger, pepper, and aromatic roots)',
                fermentationDuration: '4 to 7 days; concentrated golden "Rohi" tapped directly from the pot',
                flavorNotes: 'Lush honeyed sweetness, aromatic spice warmth, gentle acidity, and velvety full body.',
                culturalSignificance: 'Revered in Tai-Ahom royal rituals (Me-Dam-Me-Phi) and Rongali Bihu celebrations. Used both as a sacred libation and traditional restorative tonic.',
                sweetness: 5,
                smokiness: 1,
                earthiness: 3,
                pairings: 'Til Pitha, Smoked duck with black sesame, Bengena (roasted eggplant) Pitika'
            },
            {
                id: 'jou-bidwi',
                name: 'Jou Bidwi',
                subtitle: 'Crystal-Golden Bathou Ceremonial Brew',
                community: 'boro',
                communityLabel: 'Boro (Bodo)',
                badge: 'Sacred Festival Elixir',
                vesselType: 'koloh',
                servingVessel: 'Earthen Koloh & Brass Goblet',
                colorHue: 'Clear Pale Gold / Translucent Straw',
                colorHex: '#E3C16F',
                riceVariety: 'Maibra (indigenous sticky rice) & steamed aromatic Bodo paddy',
                starterCake: 'Amao (prepared with jackfruit leaves, pineapple shoots, and wild ferns)',
                fermentationDuration: '4 to 6 days; pure liquid supernatant decanted prior to dilution',
                flavorNotes: 'Crisp, clean, delicately floral, medium-sweet with a refreshing dry finish.',
                culturalSignificance: 'Indispensable to Bwisagu (Boro New Year) and Bathou religious ceremonies, where Jou is offered to Bathoubwrai (the supreme deity).',
                sweetness: 4,
                smokiness: 1,
                earthiness: 2,
                pairings: 'Oma Bedor (smoked pork with bamboo shoots), Narzi (dried jute leaf curry), fermented fish'
            },
            {
                id: 'jou-gishi',
                name: 'Jou Gishi',
                subtitle: 'Traditional Milky & Tangy Boro Brew',
                community: 'boro',
                communityLabel: 'Boro (Bodo)',
                badge: 'Everyday Hospitality',
                vesselType: 'bamboo',
                servingVessel: 'Bamboo Tumbler & Earthen Bowl',
                colorHue: 'Cloudy Pearl White',
                colorHex: '#EAE2D3',
                riceVariety: 'Steamed non-glutinous and glutinous rice blend',
                starterCake: 'Amao herbal yeast cake',
                fermentationDuration: '3 to 5 days, hand-squeezed with spring water through woven bamboo strainers',
                flavorNotes: 'Refreshing, mildly tart, nutty grain body with subtle herbal bitterness.',
                culturalSignificance: 'Shared communally after harvest labor and during village gatherings, symbolizing egalitarian fellowship among the Boro people.',
                sweetness: 3,
                smokiness: 1,
                earthiness: 4,
                pairings: 'Roasted river snails, spicy dried fish chutney, charred green chilies & salt'
            },
            {
                id: 'judima',
                name: 'Judima',
                subtitle: 'GI-Tagged Bark-Infused Dimasa Brew',
                community: 'kachari',
                communityLabel: 'Dimasa Kachari',
                badge: 'GI-Tagged Heritage',
                vesselType: 'koloh',
                servingVessel: 'Terracotta Jar (Dihu) & Bamboo Cup',
                colorHue: 'Rich Amber Gold',
                colorHex: '#C6852C',
                riceVariety: 'Bora glutinous rice cultivated in the Dima Hasao hills',
                starterCake: 'Humao (uniquely infused with dried bark of the wild Thembra tree / Acacia pennata)',
                fermentationDuration: '5 to 7 days in earthen pots sealed with banana leaves',
                flavorNotes: 'Distinctively sweet, woody-floral, aromatic bark complexity with a lingering golden warmth.',
                culturalSignificance: 'Awarded the prestigious Geographical Indication (GI) tag. Integral to Dimasa life-cycle rites—from naming newborns to weddings and Busu Dima harvest festivals.',
                sweetness: 5,
                smokiness: 2,
                earthiness: 4,
                pairings: 'Smoked hill pork, bamboo shoot stir-fry, fermented soybean (Tungrymbai / Bekang) paste'
            },
            {
                id: 'sonowal-rohi',
                name: 'Sonowal Kachari Rohi',
                subtitle: 'Aromatic Forest-Herb Golden Brew',
                community: 'kachari',
                communityLabel: 'Sonowal Kachari',
                badge: 'Upper Assam Tradition',
                vesselType: 'brass',
                servingVessel: 'Brass Bati & Bamboo Chunga',
                colorHue: 'Warm Straw Gold',
                colorHex: '#D8A448',
                riceVariety: 'Heirloom Bora & Joha aromatic rice',
                starterCake: 'Modor Pitha (crafted from 15+ Upper Assam medicinal creepers and wild pepper)',
                fermentationDuration: '4 to 6 days',
                flavorNotes: 'Fragrant Joha rice aroma, balanced honeyed sweetness, crisp herbaceous undertone.',
                culturalSignificance: 'Central to Bathow Puja, Haidang Geet festivities, and spring harvest celebrations across Upper Assam riverine villages.',
                sweetness: 4,
                smokiness: 1,
                earthiness: 3,
                pairings: 'Chargrilled river fish in banana leaf, Khar dishes, sesame-crusted smoked meats'
            }
        ];

        // 3. Five Brewing Craft Stages Data
        const CRAFT_STAGES = [
            {
                step: '01',
                title: 'Sticky Rice Preparation',
                shortTitle: 'Rice Steaming',
                subtitle: 'Selecting Heirloom Bora & Sali Cultivars',
                description: 'The foundation of Assamese rice beer is indigenous glutinous rice—such as Bora Saul, Maibra, or fragrant Joha. The grains are soaked in clear river or well water, then steamed gently over a woodfire until tender yet intact, ensuring optimal starch gelatinization without becoming mushy.',
                botanicals: ['Bora Saul (Glutinous Rice)', 'Joha Aromatic Paddy', 'Paddy Husk Ash (for Poro Apong)'],
                proTip: 'For Poro Apong, Mising brewers carefully burn dry paddy straw and husk to a fine sterile ash, folding it into warm steamed rice to impart its signature smoky hue and alkaline balance.'
            },
            {
                step: '02',
                title: 'Herbal Starter Cake Craft',
                shortTitle: 'Starter Cake',
                subtitle: 'Pitha, Epop, Amao & Humao Alchemy',
                description: 'Weeks before brewing, women forage medicinal forest leaves, roots, and barks. These botanicals are pounded with soaked rice flour into flat discs, seeded with a pinch of a previous batch, and sun-dried on bamboo trays (Dala). These cakes harbor symbiotic wild yeasts (Saccharomyces) and amylolytic molds.',
                botanicals: ['Thembra Bark (Acacia pennata)', 'Vekuri Leaves', 'Wild Jackfruit & Pineapple Shoots', 'Pipoli (Long Pepper)'],
                proTip: 'Every community names its starter cake differently: Epop (Mising), Vekuri Pitha (Ahom/Assamese), Amao (Boro), and Humao (Dimasa).'
            },
            {
                step: '03',
                title: 'Inoculation on Banana Leaves',
                shortTitle: 'Inoculation',
                subtitle: 'Cooling & Crushing the Starter Culture',
                description: 'Freshly steamed rice is spread across broad, fire-wilted banana leaves (Kol Pat) or aromatic Phrynium leaves (Kou Pat) to cool to body temperature. Once lukewarm, powdered starter cakes are dusted evenly over the rice and folded gently by hand.',
                botanicals: ['Fire-wilted Banana Leaves', 'Kou Pat (Phrynium pubinerve)', 'Sun-cured Herbal Starter Powder'],
                proTip: 'Temperature discipline is vital: if the rice is too hot, it destroys the delicate wild yeasts; if too cold, fermentation stalls.'
            },
            {
                step: '04',
                title: 'Earthen Koloh Fermentation',
                shortTitle: 'Fermentation',
                subtitle: 'Solid-State Transformation in Terracotta',
                description: 'The inoculated rice is packed into smoke-cured terracotta pots (Koloh or Dihu) or woven bamboo baskets lined with leaves. The mouth is sealed tightly with banana leaves and stored near the warm hearth (Meram) for 3 to 10 days as starches convert into natural sugars and gentle alcohol.',
                botanicals: ['Smoke-cured Terracotta Koloh', 'Hearth Warmth (25°C–30°C)', 'Natural Wild Microflora'],
                proTip: 'During peak fermentation, a sweet-fruity aroma fills the kitchen and golden liquid ("Rohi") begins pooling naturally at the bottom of the earthen vessel.'
            },
            {
                step: '05',
                title: 'Filtration & Ceremonial Pour',
                shortTitle: 'Filtration & Pour',
                subtitle: 'Conical Bamboo Strainers & First Libation',
                description: 'Depending on the brew, either the pure golden Rohi is siphoned directly, or spring water is poured over the fermented mash and filtered through a woven bamboo funnel (Tasum or Janthi) lined with clean straw. The first drops are offered to ancestors before serving in brass batis or bamboo chungas.',
                botanicals: ['Woven Bamboo Tasum Funnel', 'Clean Paddy Straw Filter', 'Brass Bati & Bamboo Chunga'],
                proTip: 'Never shake the earthen pot vigorously before decanting crystal brews like Jou Bidwi or Xaaj Rohi—patience preserves their jewel-like clarity.'
            }
        ];

        // ==================== RENDER FUNCTIONS ====================

        function renderRatingDots(score, colorClass = 'bg-terracotta') {
            let dots = '';
            for (let i = 1; i <= 5; i++) {
                dots += `<span class="inline-block w-2.5 h-2.5 rounded-full ${i <= score ? colorClass : 'bg-bamboo/40'}"></span>`;
            }
            return `<div class="flex items-center gap-1" title="${score}/5">${dots}</div>`;
        }

        function renderBrewCards(filter = 'all') {
            const grid = document.getElementById('brew-grid');
            const filtered = filter === 'all' 
                ? BREWS_DATA 
                : BREWS_DATA.filter(b => b.community === filter);

            grid.innerHTML = filtered.map(brew => `
                <article 
                    onclick="openBrewModal('${brew.id}')"
                    class="brew-card cursor-pointer bg-parchment rounded-3xl border border-bamboo/60 p-6 flex flex-col justify-between group relative overflow-hidden"
                >
                    <!-- Top Subtle Accent Bar -->
                    <div class="absolute top-0 left-0 right-0 h-1.5" style="background-color: ${brew.colorHex}"></div>

                    <div>
                        <!-- Header Meta -->
                        <div class="flex items-center justify-between gap-2 mb-4">
                            <span class="text-xs font-bold uppercase tracking-wider text-terracotta bg-terracotta/10 px-3 py-1 rounded-full">
                                ${brew.communityLabel}
                            </span>
                            <span class="text-[11px] font-semibold text-forest bg-forest/10 px-2.5 py-1 rounded-full">
                                ${brew.badge}
                            </span>
                        </div>

                        <!-- Vessel Illustration -->
                        <div class="my-3 py-3 rounded-2xl bg-parchmentDark/60 border border-bamboo/30 group-hover:scale-[1.02] transition-transform">
                            ${VESSEL_SVGS[brew.vesselType]}
                        </div>

                        <!-- Title & Subtitle -->
                        <h3 class="font-serif text-2xl sm:text-3xl font-bold text-forest group-hover:text-terracotta transition-colors mt-4">
                            ${brew.name}
                        </h3>
                        <p class="text-xs font-semibold uppercase tracking-wide text-ash/65 mt-0.5">
                            ${brew.subtitle}
                        </p>

                        <!-- Concise Description -->
                        <p class="text-sm text-ash/85 mt-3 line-clamp-3 leading-relaxed">
                            ${brew.flavorNotes}
                        </p>
                    </div>

                    <!-- Footer Info & Trigger -->
                    <div class="pt-5 mt-5 border-t border-bamboo/40 flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <span class="w-3.5 h-3.5 rounded-full border border-ash/30 shadow-inner" style="background-color: ${brew.colorHex}"></span>
                            <span class="text-xs font-medium text-ash/75 truncate max-w-[140px]">${brew.colorHue.split('/')[0]}</span>
                        </div>
                        <span class="inline-flex items-center gap-1 text-xs font-bold text-terracotta group-hover:translate-x-1 transition-transform">
                            Inspect Profile
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        // Modal Logic
        function openBrewModal(brewId) {
            const brew = BREWS_DATA.find(b => b.id === brewId);
            if (!brew) return;

            const modal = document.getElementById('brew-modal');
            const content = document.getElementById('modal-content');

            content.innerHTML = `
                <div class="flex flex-col sm:flex-row items-start sm:items-center gap-5 pb-6 border-b border-bamboo/50">
                    <div class="w-24 h-24 rounded-2xl bg-parchmentDark border border-bamboo/50 flex items-center justify-center shrink-0">
                        ${VESSEL_SVGS[brew.vesselType]}
                    </div>
                    <div class="space-y-1.5 pr-8">
                        <div class="flex flex-wrap items-center gap-2">
                            <span class="text-xs font-bold uppercase tracking-wider text-parchment bg-terracotta px-3 py-1 rounded-full">
                                ${brew.communityLabel}
                            </span>
                            <span class="text-xs font-semibold text-forest bg-forest/10 px-3 py-1 rounded-full">
                                ${brew.badge}
                            </span>
                        </div>
                        <h3 id="modal-title" class="font-serif text-3xl sm:text-4xl font-bold text-forest">${brew.name}</h3>
                        <p class="text-sm font-medium text-ash/75">${brew.subtitle}</p>
                    </div>
                </div>

                <!-- 6 Core Ethnobotanical & Cultural Attributes Grid -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="p-4 rounded-2xl bg-parchmentDark/60 border border-bamboo/40">
                        <span class="text-[11px] font-bold uppercase tracking-wider text-terracotta block mb-1">Starter Cake & Botanicals</span>
                        <p class="text-sm text-ash font-medium leading-relaxed">${brew.starterCake}</p>
                    </div>
                    <div class="p-4 rounded-2xl bg-parchmentDark/60 border border-bamboo/40">
                        <span class="text-[11px] font-bold uppercase tracking-wider text-terracotta block mb-1">Heirloom Rice Variety</span>
                        <p class="text-sm text-ash font-medium leading-relaxed">${brew.riceVariety}</p>
                    </div>
                    <div class="p-4 rounded-2xl bg-parchmentDark/60 border border-bamboo/40">
                        <span class="text-[11px] font-bold uppercase tracking-wider text-terracotta block mb-1">Fermentation Duration</span>
                        <p class="text-sm text-ash font-medium leading-relaxed">${brew.fermentationDuration}</p>
                    </div>
                    <div class="p-4 rounded-2xl bg-parchmentDark/60 border border-bamboo/40">
                        <span class="text-[11px] font-bold uppercase tracking-wider text-terracotta block mb-1">Traditional Serving Vessel</span>
                        <p class="text-sm text-ash font-medium leading-relaxed">${brew.servingVessel}</p>
                    </div>
                </div>

                <!-- Sensory & Cultural Significance -->
                <div class="space-y-4">
                    <div class="p-5 rounded-2xl bg-forest text-parchment space-y-2">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-bold uppercase tracking-wider text-honey">Tasting & Flavor Notes</span>
                            <span class="inline-flex items-center gap-2 text-xs text-parchment/80">
                                <span class="w-3 h-3 rounded-full border border-white/40" style="background-color: ${brew.colorHex}"></span>
                                ${brew.colorHue}
                            </span>
                        </div>
                        <p class="text-sm sm:text-base text-parchment/95 leading-relaxed">${brew.flavorNotes}</p>
                        
                        <div class="grid grid-cols-3 gap-4 pt-3 mt-3 border-t border-parchment/15 text-xs">
                            <div>
                                <span class="text-parchment/70 block mb-1">Sweetness</span>
                                ${renderRatingDots(brew.sweetness, 'bg-honey')}
                            </div>
                            <div>
                                <span class="text-parchment/70 block mb-1">Smokiness</span>
                                ${renderRatingDots(brew.smokiness, 'bg-honey')}
                            </div>
                            <div>
                                <span class="text-parchment/70 block mb-1">Earthiness</span>
                                ${renderRatingDots(brew.earthiness, 'bg-honey')}
                            </div>
                        </div>
                    </div>

                    <div class="p-5 rounded-2xl bg-parchmentDark/80 border border-bamboo/50 space-y-1.5">
                        <span class="text-xs font-bold uppercase tracking-wider text-forest block">Cultural & Ritual Significance</span>
                        <p class="text-sm text-ash/90 leading-relaxed">${brew.culturalSignificance}</p>
                    </div>

                    <div class="flex flex-wrap items-center gap-2 text-xs text-ash/80 pt-1">
                        <span class="font-bold text-terracotta">Traditional Pairings:</span>
                        <span>${brew.pairings}</span>
                    </div>
                </div>
            `;

            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }

        function closeBrewModal() {
            const modal = document.getElementById('brew-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = '';
        }

        // Render Craft Stages Explorer
        let activeCraftIndex = 0;

        function renderCraftExplorer() {
            const navContainer = document.getElementById('craft-steps-nav');
            const displayContainer = document.getElementById('craft-stage-display');

            navContainer.innerHTML = CRAFT_STAGES.map((stage, idx) => {
                const isActive = idx === activeCraftIndex;
                return `
                    <button 
                        onclick="selectCraftStage(${idx})"
                        class="p-3.5 rounded-2xl text-left transition-all border ${
                            isActive 
                            ? 'bg-forest text-parchment border-forest shadow-lg scale-[1.02]' 
                            : 'bg-parchment text-ash border-bamboo/60 hover:border-terracotta'
                        }"
                    >
                        <span class="font-serif text-lg font-bold block ${isActive ? 'text-honey' : 'text-terracotta'}">Stage ${stage.step}</span>
                        <span class="text-xs sm:text-sm font-semibold block truncate mt-0.5">${stage.shortTitle}</span>
                    </button>
                `;
            }).join('');

            const current = CRAFT_STAGES[activeCraftIndex];
            displayContainer.innerHTML = `
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-7 space-y-4">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-terracotta/10 text-terracotta text-xs font-bold uppercase tracking-wider">
                            Stage ${current.step} of 05 • ${current.subtitle}
                        </div>
                        <h3 class="font-serif text-3xl sm:text-4xl font-bold text-forest">${current.title}</h3>
                        <p class="text-ash/90 text-sm sm:text-base leading-relaxed">
                            ${current.description}
                        </p>
                        
                        <!-- Brewer's Note Box -->
                        <div class="p-4 rounded-2xl bg-parchmentDark border-l-4 border-honey text-xs sm:text-sm text-ash/90">
                            <strong class="text-forest block mb-1">Master Brewer's Wisdom:</strong>
                            ${current.proTip}
                        </div>
                    </div>

                    <div class="lg:col-span-5 bg-forest text-parchment rounded-2xl p-6 space-y-4 shadow-inner">
                        <span class="text-xs font-bold uppercase tracking-widest text-honey block">Key Botanicals & Materials</span>
                        <ul class="space-y-3">
                            ${current.botanicals.map(item => `
                                <li class="flex items-center gap-3 text-sm bg-forestLight/70 px-4 py-3 rounded-xl border border-parchment/10">
                                    <span class="w-2 h-2 rounded-full bg-honey shrink-0"></span>
                                    <span>${item}</span>
                                </li>
                            `).join('')}
                        </ul>

                        <!-- Next/Prev Quick Navigation -->
                        <div class="flex items-center justify-between pt-3 border-t border-parchment/15">
                            <button 
                                onclick="selectCraftStage(${(activeCraftIndex - 1 + CRAFT_STAGES.length) % CRAFT_STAGES.length})"
                                class="text-xs font-semibold text-parchment/80 hover:text-honey flex items-center gap-1 py-1"
                            >
                                ← Previous Stage
                            </button>
                            <button 
                                onclick="selectCraftStage(${(activeCraftIndex + 1) % CRAFT_STAGES.length})"
                                class="text-xs font-semibold text-honey hover:text-honeyLight flex items-center gap-1 py-1"
                            >
                                Next Stage →
                            </button>
                        </div>
                    </div>
                </div>
            `;
        }

        function selectCraftStage(index) {
            activeCraftIndex = index;
            renderCraftExplorer();
        }

        // Render Tasting Comparison Matrix
        function renderTastingMatrix(highlight = 'all') {
            const tbody = document.getElementById('matrix-tbody');
            tbody.innerHTML = BREWS_DATA.map(brew => {
                let rowOpacity = 'opacity-100';
                let rowBg = 'hover:bg-parchmentDark/60';
                
                if (highlight === 'sweet' && brew.sweetness < 4) {
                    rowOpacity = 'opacity-40';
                } else if (highlight === 'smoky' && brew.smokiness < 2 && brew.earthiness < 4) {
                    rowOpacity = 'opacity-40';
                } else if (highlight !== 'all') {
                    rowBg = 'bg-honey/10 hover:bg-honey/20';
                }

                return `
                    <tr class="transition-all ${rowOpacity} ${rowBg}">
                        <td class="py-4 px-5">
                            <button onclick="openBrewModal('${brew.id}')" class="text-left group">
                                <span class="font-serif text-lg font-bold text-forest group-hover:text-terracotta transition-colors block">${brew.name}</span>
                                <span class="text-xs text-ash/70">${brew.communityLabel}</span>
                            </button>
                        </td>
                        <td class="py-4 px-4">
                            <div class="flex items-center gap-2">
                                <span class="w-4 h-4 rounded-full border border-ash/30 shrink-0" style="background-color: ${brew.colorHex}"></span>
                                <span class="text-xs text-ash/85">${brew.colorHue.split('/')[0]}</span>
                            </div>
                        </td>
                        <td class="py-4 px-4 text-xs font-semibold text-forest">
                            ${brew.starterCake.split('(')[0].trim()}
                        </td>
                        <td class="py-4 px-4">${renderRatingDots(brew.sweetness, 'bg-honey')}</td>
                        <td class="py-4 px-4">${renderRatingDots(brew.smokiness, 'bg-terracotta')}</td>
                        <td class="py-4 px-4">${renderRatingDots(brew.earthiness, 'bg-forest')}</td>
                        <td class="py-4 px-5 text-xs text-ash/85 max-w-xs">${brew.pairings}</td>
                    </tr>
                `;
            }).join('');
        }

        // ==================== EVENT LISTENERS ====================
        document.addEventListener('DOMContentLoaded', () => {
            // Initial Renders
            renderBrewCards('all');
            renderCraftExplorer();
            renderTastingMatrix('all');

            // Community Filter Tabs
            const filterBtns = document.querySelectorAll('.filter-btn');
            filterBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    filterBtns.forEach(b => {
                        b.classList.remove('bg-forest', 'text-parchment', 'shadow-md');
                        b.classList.add('bg-parchmentDark', 'text-ash');
                    });
                    btn.classList.remove('bg-parchmentDark', 'text-ash');
                    btn.classList.add('bg-forest', 'text-parchment', 'shadow-md');
                    renderBrewCards(btn.dataset.filter);
                });
            });

            // Matrix Highlight Buttons
            const highlightBtns = document.querySelectorAll('.matrix-highlight-btn');
            highlightBtns.forEach(btn => {
                btn.addEventListener('click', () => {
                    highlightBtns.forEach(b => {
                        b.classList.remove('bg-forest', 'text-parchment');
                        b.classList.add('text-ash');
                    });
                    btn.classList.remove('text-ash');
                    btn.classList.add('bg-forest', 'text-parchment');
                    renderTastingMatrix(btn.dataset.highlight);
                });
            });

            // Modal Close Handlers
            document.getElementById('close-modal-btn').addEventListener('click', closeBrewModal);
            document.getElementById('brew-modal').addEventListener('click', (e) => {
                if (e.target.id === 'brew-modal') closeBrewModal();
            });
            document.addEventListener('keydown', (e) => {
                if (e.key === 'Escape') closeBrewModal();
            });

            // Mobile Navigation Toggle
            const mobileMenuBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            mobileMenuBtn.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });
            document.querySelectorAll('.mobile-nav-link').forEach(link => {
                link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
            });
        });
    </script>
</body>
</html>
```
