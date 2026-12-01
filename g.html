import React, { useEffect, useMemo, useRef, useState } from "react";
import { ShoppingBag, Plus, Minus, X, Star, Sparkles, Gem, Truck, BadgeCheck, MessageCircle, ChevronDown, MapPin, Phone, Instagram, ArrowRight, ArrowDown, Crown, Heart, Check, Menu, Gift, RotateCw, Pause, Play, Package, Hand, Clock, Search, Eye, Home, Languages, ChevronLeft, ChevronRight, Send, ShieldCheck, Music2, Lock } from "lucide-react";
import img1 from "container:///mnt/data/src/assets/da951fef01d8dfaa-img-u7532524372098188938-1.jpg";
import img2 from "container:///mnt/data/src/assets/c6416f086939cfa9-img-u7532524372098188938-2.jpg";
import img3 from "container:///mnt/data/src/assets/62adc855ac2fe737-img-u7532524372098188938-3.jpg";
import img4 from "container:///mnt/data/src/assets/7f1b98ee446ea830-img-u7532524372098188938-4.jpg";
import img5 from "container:///mnt/data/src/assets/9adf8a3fa2255d8e-img-u7532524372098188938-5.jpg";
import img6 from "container:///mnt/data/src/assets/93cf2fadffc204a5-img-u7532524372098188938-6.jpg";
import img7 from "container:///mnt/data/src/assets/deb886e0dc4baecf-img-u7532524372098188938-7.jpg";
import img8 from "container:///mnt/data/src/assets/71b0877f4224c741-img-u7532524372098188938-8.jpg";
import img9 from "container:///mnt/data/src/assets/5e7518a86d88eac9-img-u7532524372098188938-9.jpg";
import img10 from "container:///mnt/data/src/assets/b762f8e0b05234bc-img-u7532524372098188938-10.jpg";
import img11 from "container:///mnt/data/src/assets/1ef3aba7cacaecb9-img-u7532166750142143787-1.jpg";
import img12 from "container:///mnt/data/src/assets/7b626a10b07c48fc-img-u7532544996942200921-2.jpg";
import img13 from "container:///mnt/data/src/assets/45ee1ac11bf8374d-img-u7532544996942200921-3.jpg";
import img14 from "container:///mnt/data/src/assets/1055dfdcd5396f6a-img-u7532544996942200921-1.jpg";

const WA_DISPLAY = "0605 770 105";
const WHATSAPP_BASE = "https://wa.me/212605770105";
type Lang = "DAR" | "FR" | "EN" | "AR";
type T4 = [string, string, string, string];
const LIDX: Record<Lang, number> = { DAR: 0, FR: 1, EN: 2, AR: 3 };
const tr = (v: T4, lang: Lang) => v[LIDX[lang]];
const LANGS: { code: Lang; label: string }[] = [
  { code: "EN", label: "EN" },
  { code: "DAR", label: "DAR" },
  { code: "FR", label: "FR" },
  { code: "AR", label: "عربي" },
];

const UI = {
  loading: ["LOADING", "CHARGEMENT", "LOADING", "جارٍ التحميل"] as T4,
  preparing: ["Kanwjdo lik 3alam dyal perles w dahab", "Nous préparons votre monde de perles et d'or", "We are preparing your world of pearls and gold", "نُجهّز لكِ عالم اللؤلؤ والذهب"] as T4,
  loadingLuxury: ["Kan7mlo luxe…", "Chargement du luxe…", "Loading luxury…", "جارٍ تحميل الفخامة…"] as T4,
  preparingUniverse: ["Kanwjdo l'3alam dyalek…", "Nous préparons votre univers…", "Preparing your universe…", "نُجهّز عالمكِ…"] as T4,
  almostReady: ["9rib wajda…", "Presque prêt…", "Almost ready…", "أوشك على الجاهزية…"] as T4,
  enter: ["DKHOL L 3ALAM DYALI", "ENTRER DANS MON MONDE", "ENTER MY WORLD", "ادخلي إلى عالمي"] as T4,
  enterAlt: ["ENTRER — Chouf site", "ENTRER — Voir le site", "ENTER — See the site", "ادخلي — شوفي الموقع"] as T4,
  introNote: ["Solde • Nouvelle collection • Livraison partout", "Soldes • Nouvelle collection • Livraison partout", "Sale • New collection • Delivery everywhere", "تخفيضات • تشكيلة جديدة • توصيل في كل مكان"] as T4,
  introDesc: ["Khayal 3ilmi… lma3na dyal l'anaka.", "Science-fiction… le sens de l'élégance.", "Sci-fi fantasy… the meaning of elegance.", "خيال علمي… معنى الأناقة."] as T4,
  introSub: ["Un monde où les perles brillent comme des étoiles.", "Un monde où les perles brillent comme des étoiles.", "A world where pearls shine like stars.", "عالمٌ تلمع فيه اللآلئ كالنجوم."] as T4,
  introTag: ["LUXE • KHAYAL • L'MAGHRIB", "LUXE • FANTAISIE • MAROC", "LUXURY • FANTASY • MOROCCO", "فخامة • خيال • المغرب"] as T4,
  chooseLang: ["Khtar lougha :", "Choisissez la langue :", "Choose language:", "اختاري اللغة:"] as T4,
  marquee: ["SOLDE • NOUVELLE COLLECTION • LIVRAISON PARTOUT • PERLES & DORÉ • SOLDE • NOUVELLE COLLECTION • LIVRAISON PARTOUT • PERLES & DORÉ • ", "SOLDES • NOUVELLE COLLECTION • LIVRAISON PARTOUT • PERLES & DORÉ • SOLDES • NOUVELLE COLLECTION • LIVRAISON PARTOUT • PERLES & DORÉ • ", "SALE • NEW COLLECTION • DELIVERY EVERYWHERE • PEARLS & GOLD • SALE • NEW COLLECTION • DELIVERY EVERYWHERE • PEARLS & GOLD • ", "تخفيضات • تشكيلة جديدة • توصيل في كل مكان • لؤلؤ وذهبي • تخفيضات • تشكيلة جديدة • توصيل في كل مكان • لؤلؤ وذهبي • "] as T4,
  saleWord: ["SOLDE", "SOLDES", "SALE", "تخفيض"] as T4,
  collectionNav: ["Collection", "Collection", "Collection", "التشكيلة"] as T4,
  whyNav: ["3lach SKN ?", "Pourquoi SKN ?", "Why SKN ?", "لماذا SKN؟"] as T4,
  howNav: ["Kifach Tcommandi ?", "Comment commander ?", "How to order ?", "كيف أطلب؟"] as T4,
  reviewsNav: ["Avis", "Avis", "Reviews", "الآراء"] as T4,
  faqNav: ["FAQ", "FAQ", "FAQ", "الأسئلة"] as T4,
  cartBtn: ["Panier", "Panier", "Cart", "السلة"] as T4,
  whatsappBtn: ["WhatsApp", "WhatsApp", "WhatsApp", "واتساب"] as T4,
  heroEyebrow: ["Nouvelle collection • Solde", "Nouvelle collection • Soldes", "New collection • Sale", "تشكيلة جديدة • تخفيضات"] as T4,
  heroSubtitle: ["L Nsa o Rjal — Khayal 3ilmi… lma3na dyal l'anaka", "Pour Femmes & Hommes — Science-fiction… le sens de l'élégance", "For Women & Men — Sci-fi fantasy… the meaning of elegance", "للنساء والرجال — خيال علمي… معنى الأناقة"] as T4,
  heroDesc: ["Perles qui brillent comme des étoiles, doré li kaylm3, w bordeaux li kay3ti l'prestige. Kol pièce kat3awd 7kaya — dyalek nti.", "Des perles qui brillent comme des étoiles, un doré lumineux et un bordeaux prestigieux. Chaque pièce raconte une histoire — la vôtre.", "Pearls that shine like stars, radiant gold and prestigious burgundy. Every piece tells a story — yours.", "لآلئ تلمع كالنجوم، وذهبي مُشعّ، وعنّابي يمنح الفخامة. كل قطعة تحكي حكاية — حكايتكِ أنتِ."] as T4,
  shopCollection: ["Chouf Collection", "Voir la Collection", "Shop Collection", "شوف المجموعة"] as T4,
  orderWA: ["Commander f WhatsApp", "Commander sur WhatsApp", "Order on WhatsApp", "اطلب عبر واتساب"] as T4,
  upTo: ["Jusqu'à −25% solde", "Jusqu'à −25% de réduction", "Up to −25% off", "حتى −25% تخفيض"] as T4,
  stockLimited: ["Stock limité", "Stock limité", "Limited stock", "مخزون محدود"] as T4,
  luxuryBox: ["Boîte luxe offerte", "Boîte luxe offerte", "Free luxury box", "علبة فاخرة مجانية"] as T4,
  loved: ["Nsa l'Maghrib kay7ebbo SKN", "Les femmes du Maroc adorent SKN", "Women across Morocco love SKN", "نساء المغرب يعشقن SKN"] as T4,
  bestSeller: ["SOLDE −25% • BEST SELLER", "SOLDES −25% • BEST-SELLER", "SALE −25% • BEST SELLER", "تخفيض −25% • الأكثر مبيعاً"] as T4,
  available: ["Disponible", "Disponible", "Available", "متوفرة"] as T4,
  seeIt: ["Choufha", "Voir", "See it", "شوفيها"] as T4,
  fantasy: ["Khayal 3ilmi", "Fantaisie", "Sci-fi fantasy", "خيال علمي"] as T4,
  collectionEyebrow: ["Collection • Solde", "Collection • Soldes", "Collection • Sale", "التشكيلة • تخفيضات"] as T4,
  collectionTitleA: ["La Collection", "La Collection", "The Collection", "التشكيلة"] as T4,
  collectionTitleB: ["dyalek", "pour vous", "for you", "من أجلكِ"] as T4,
  collectionSub: ["Khtari taille dyalek, quantité, w zidih l panier — wla sifti direct f WhatsApp.", "Choisissez votre taille et votre quantité, ajoutez au panier — ou envoyez directement sur WhatsApp.", "Choose your size and quantity, add it to your cart — or send it directly on WhatsApp.", "اختاري مقاسكِ وكميتكِ، وأضيفيها إلى السلة — أو أرسلي مباشرة عبر واتساب."] as T4,
  piecesLabel: ["14 pièces • Jusqu'à −25%", "14 pièces • Jusqu'à −25%", "14 pieces • Up to −25%", "14 قطعة • حتى −25%"] as T4,
  filterAll: ["Kolchi", "Tous", "All", "الكل"] as T4,
  filterWomen: ["Nsa", "Femmes", "Women", "نساء"] as T4,
  filterMen: ["Rjal", "Hommes", "Men", "رجال"] as T4,
  filterChains: ["Chains", "Chaînes", "Chains", "سلاسل"] as T4,
  filterWatches: ["Watches", "Montres", "Watches", "ساعات"] as T4,
  catWomen: ["NSA", "FEMMES", "WOMEN", "نساء"] as T4,
  catMen: ["RJAL", "HOMMES", "MEN", "رجال"] as T4,
  catChains: ["CHAINS", "CHAÎNES", "CHAINS", "سلاسل"] as T4,
  catWatches: ["WATCHES", "MONTRES", "WATCHES", "ساعات"] as T4,
  dividerWomen: ["NSA — LUXE & ANACA", "FEMMES — LUXE & ÉLÉGANCE", "WOMEN — LUXURY & ELEGANCE", "نساء — فخامة وأناقة"] as T4,
  dividerMen: ["RJAL — QOWA & GREY", "HOMMES — PUISSANCE & GRIS", "MEN — POWER & GREY", "رجال — قوة ورمادي"] as T4,
  dividerChains: ["CHAINS — PERLES & DORÉ", "CHAÎNES — PERLES & DORÉ", "CHAINS — PEARLS & GOLD", "سلاسل — لؤلؤ وذهبي"] as T4,
  filterLabel: ["Khtar catégorie :", "Choisissez une catégorie :", "Choose a category:", "اختاري الفئة:"] as T4,
  womenHeroTitle: ["Nsa — Jayin 9rib", "Femmes — Bientôt", "Women — Coming Soon", "نساء — قريباً"] as T4,
  womenHeroDesc: ["Collection Nsa jaya 9rib. Sifti tsawer f WhatsApp.", "La collection Femmes arrive bientôt. Envoyez vos photos sur WhatsApp.", "The Women collection is coming soon. Send photos on WhatsApp.", "تشكيلة النساء قادمة قريباً. أرسلي الصور عبر واتساب."] as T4,
  menHeroTitle: ["Rjal — Lunettes Solaires", "Hommes — Lunettes Solaires", "Men — Sunglasses", "رجال — نظارات شمسية"] as T4,
  menHeroDesc: ["13 pièces réelles — lunettes solaires Rjal, b photos 7a9i9iya.", "13 pièces réelles — lunettes de soleil Hommes, avec de vraies photos.", "13 real pieces — Men's sunglasses, with real photos.", "13 قطعة حقيقية — نظارات شمسية للرجال، بصور حقيقية."] as T4,
  chainsHeroTitle: ["Chains — Perles & Doré", "Chaînes — Perles & Doré", "Chains — Pearls & Gold", "سلاسل — لؤلؤ وذهبي"] as T4,
  chainsHeroDesc: ["Chaîne lunettes perles blanches + doré.", "Chaîne lunettes en perles blanches + doré.", "White pearl glasses chain + gold.", "سلسلة نظارات لؤلؤ أبيض + ذهبي."] as T4,
  watchesHeroTitle: ["Watches — Jayin 9rib", "Montres — Bientôt", "Watches — Coming Soon", "ساعات — قريباً"] as T4,
  watchesHeroDesc: ["Collection Watches jaya 9rib. Sifti tsawer f WhatsApp.", "La collection Montres arrive bientôt. Envoyez vos photos sur WhatsApp.", "The Watches collection is coming soon. Send photos on WhatsApp.", "تشكيلة الساعات قادمة قريباً. أرسلي الصور عبر واتساب."] as T4,
  exploreCat: ["Chouf had catégorie", "Voir cette catégorie", "Shop this category", "شوف هذه الفئة"] as T4,
  comingSoon: ["Coming Soon", "Bientôt", "Coming Soon", "قريباً"] as T4,
  comingSoonTitle: ["Jayin 9rib — Coming Soon", "Bientôt — Coming Soon", "Coming Soon", "قادمة قريباً"] as T4,
  comingSoonDesc: ["Had catégorie baqi ma wajdach. Sifti tsawer f WhatsApp bach n7atto les vrais produits.", "Cette catégorie n'est pas encore prête. Envoyez vos photos sur WhatsApp pour ajouter les vrais produits.", "This category is not ready yet. Send photos on WhatsApp so we can add the real products.", "هذه الفئة ليست جاهزة بعد. أرسلي الصور عبر واتساب لنضيف المنتجات الحقيقية."] as T4,
  sendPhotos: ["Sifti tsawer f WhatsApp", "Envoyer des photos sur WhatsApp", "Send photos on WhatsApp", "أرسلي الصور عبر واتساب"] as T4,
  showingCount: ["Kayban :", "Affichage :", "Showing:", "يُعرض:"] as T4,
  priceNote: ["Prix solde valables selon stock disponible. Confirmation f WhatsApp 9bl l'envoi.", "Prix soldés selon le stock disponible. Confirmation sur WhatsApp avant l'envoi.", "Sale prices depend on available stock. Confirmation on WhatsApp before shipping.", "أسعار التخفيض حسب المخزون المتوفر. التأكيد عبر واتساب قبل الإرسال."] as T4,
  priceChangesWithSize: ["Taman kaytbedel 3la 7sab size", "Le prix change selon la taille", "Price changes with size", "السعر يتغير حسب المقاس"] as T4,
  sizeLabel: ["TAILLE / SIZE", "TAILLE", "SIZE", "المقاس"] as T4,
  totalLabel: ["Total :", "Total :", "Total:", "المجموع :"] as T4,
  addBtn: ["Ajouter", "Ajouter", "Add", "أضيفي"] as T4,
  decQty: ["Diminuer quantité", "Diminuer la quantité", "Decrease quantity", "تقليل الكمية"] as T4,
  incQty: ["Augmenter quantité", "Augmenter la quantité", "Increase quantity", "زيادة الكمية"] as T4,
  bioBtn: ["Bio / Description", "Bio / Description", "Bio / Description", "الوصف"] as T4,
  bioHide: ["Khebbi Bio", "Masquer la bio", "Hide bio", "إخفاء الوصف"] as T4,
  spinHint: ["Jbed b se3bek bach dor tswira", "Faites glisser pour faire tourner la photo", "Drag to spin the photo", "اسحبي بإصبعكِ لتدوير الصورة"] as T4,
  view360: ["360°", "360°", "360°", "360°"] as T4,
  whyEyebrow: ["Pourquoi nous ?", "Pourquoi nous ?", "Why us ?", "لماذا نحن؟"] as T4,
  whyTitleA: ["3lach", "Pourquoi", "Why", "لماذا"] as T4,
  whyTitleB: ["SKN ?", "SKN ?", "SKN ?", "SKN؟"] as T4,
  setRoyalTitle: ["SKN Black Classic + Box — Baqi ghir 6 pièces", "SKN Black Classic + Box — Il ne reste que 6 pièces", "SKN Black Classic + Box — Only 6 pieces left", "SKN الأسود الكلاسيكي + العلبة — لم يتبقَّ سوى 6 قطع"] as T4,
  setRoyalSub: ["299 DH au lieu de 399 DH • Boîte luxe offerte", "299 DH au lieu de 399 DH • Boîte luxe offerte", "299 DH instead of 399 DH • Free luxury box", "299 درهم بدل 399 درهم • علبة فاخرة مجانية"] as T4,
  setRoyalBtn: ["Chouf Black Classic", "Voir le Black Classic", "See Black Classic", "شوف الأسود الكلاسيكي"] as T4,
  howEyebrow: ["Simple & rapide", "Simple & rapide", "Simple & fast", "بسيط وسريع"] as T4,
  howTitleA: ["Kifach", "Comment", "How to", "كيف"] as T4,
  howTitleB: ["Tcommandi ?", "commander ?", "order ?", "أطلب؟"] as T4,
  startOrder: ["Bda commande f WhatsApp", "Commencer une commande sur WhatsApp", "Start an order on WhatsApp", "ابدئي الطلب عبر واتساب"] as T4,
  reviewsEyebrow: ["Avis • Nsa dyalna", "Avis • Nos femmes", "Reviews • Our women", "الآراء • نساؤنا"] as T4,
  reviewsTitleA: ["Chno galo", "Ce qu'elles disent", "What they say", "ماذا قلن"] as T4,
  reviewsTitleB: ["3lina ?", "de nous ?", "about us ?", "عنّا؟"] as T4,
  faqEyebrow: ["Questions", "Questions", "Questions", "الأسئلة"] as T4,
  faqTitleA: ["FAQ —", "FAQ —", "FAQ —", "الأسئلة الشائعة —"] as T4,
  faqTitleB: ["Sowelti ?", "Vos questions ?", "Your questions ?", "أسئلتكِ؟"] as T4,
  faqSub: ["Ila baqi 3ndek soual, sifti lina f WhatsApp.", "Si vous avez encore une question, écrivez-nous sur WhatsApp.", "If you still have a question, message us on WhatsApp.", "إذا بقي عندكِ سؤال، راسلينا عبر واتساب."] as T4,
  showMore: ["Show more — Chouf ga3 les questions", "Voir plus — Toutes les questions", "Show more — See all questions", "عرض المزيد — شوف جميع الأسئلة"] as T4,
  showLess: ["Show less", "Voir moins", "Show less", "عرض أقل"] as T4,
  ctaEyebrow: ["Dkhol l 3alam dyali", "Entrez dans mon monde", "Enter my world", "ادخلي إلى عالمي"] as T4,
  ctaTitleA: ["Nti", "Vous êtes", "You are", "أنتِ"] as T4,
  ctaTitleB: ["l'étoile", "l'étoile", "the star", "النجمة"] as T4,
  ctaTitleC: ["dyal l'histoire.", "de l'histoire.", "of the story.", "نجمة الحكاية."] as T4,
  ctaDesc: ["Commandi daba f WhatsApp — stock limité, solde kaymchi dghya.", "Commandez maintenant sur WhatsApp — stock limité, les soldes partent vite.", "Order now on WhatsApp — limited stock, the sale goes fast.", "اطلبي الآن عبر واتساب — مخزون محدود، والتخفيضات تنتهي بسرعة."] as T4,
  contactTitle: ["CONTACT", "CONTACT", "CONTACT", "تواصل"] as T4,
  linksTitle: ["LIENS", "LIENS", "LINKS", "روابط"] as T4,
  deliveryEverywhere: ["Livraison partout f l'Maghrib", "Livraison partout au Maroc", "Delivery all over Morocco", "التوصيل في جميع أنحاء المغرب"] as T4,
  footerDesc: ["Khayal 3ilmi… lma3na dyal l'anaka. Bijoux perles & doré, b 7ob mn l'Maghrib.", "Science-fiction… le sens de l'élégance. Bijoux en perles et doré, avec amour depuis le Maroc.", "Sci-fi fantasy… the meaning of elegance. Pearl & gold jewellery, with love from Morocco.", "خيال علمي… معنى الأناقة. مجوهرات لؤلؤ وذهبي، بحب من المغرب."] as T4,
  madeWithLove: ["Fait avec amour à Casablanca", "Fait avec amour à Casablanca", "Made with love in Casablanca", "صُنع بحب في الدار البيضاء"] as T4,
  rights: ["Tous droits réservés SKN ©", "Tous droits réservés SKN ©", "All rights reserved SKN ©", "جميع الحقوق محفوظة SKN ©"] as T4,
  rightsEnd: ["• Solde • Perles • Doré", "• Soldes • Perles • Doré", "• Sale • Pearls • Gold", "• تخفيضات • لؤلؤ • ذهبي"] as T4,
  cartTitle: ["Panier dyalek", "Votre panier", "Your cart", "سلّتكِ"] as T4,
  cartSub: ["article(s) • Solde appliqué", "article(s) • Réduction appliquée", "item(s) • Sale applied", "قطعة • تم تطبيق التخفيض"] as T4,
  cartEmpty: ["Panier khawi", "Panier vide", "Cart is empty", "السلة فارغة"] as T4,
  cartEmptySub: ["Zidi chi pièce li katlm3 3lik.", "Ajoutez une pièce qui vous illumine.", "Add a piece that shines on you.", "أضيفي قطعة تلمع عليكِ."] as T4,
  sizeInCart: ["Taille :", "Taille :", "Size:", "المقاس :"] as T4,
  subtotal: ["Sous-total solde", "Sous-total soldé", "Sale subtotal", "المجموع الفرعي بعد التخفيض"] as T4,
  youSave: ["Katwffri (solde)", "Vous économisez (soldes)", "You save (sale)", "توفّرين (تخفيض)"] as T4,
  totalWord: ["Total", "Total", "Total", "المجموع"] as T4,
  deliveryNote: ["Tawsil kayt7sab 7asab mdina — nconfirmiw m3ak f WhatsApp.", "Livraison calculée selon la ville — nous confirmons avec vous sur WhatsApp.", "Delivery depends on your city — we confirm with you on WhatsApp.", "يُحسب التوصيل حسب المدينة — نؤكده معكِ عبر واتساب."] as T4,
  orderViaWA: ["Commander via WhatsApp", "Commander via WhatsApp", "Order via WhatsApp", "اطلبي عبر واتساب"] as T4,
  clearCart: ["Vider le panier", "Vider le panier", "Empty cart", "إفراغ السلة"] as T4,
  closeCart: ["Fermer le panier", "Fermer le panier", "Close cart", "إغلاق السلة"] as T4,
  close: ["Fermer", "Fermer", "Close", "إغلاق"] as T4,
  remove: ["Retirer", "Retirer", "Remove", "إزالة"] as T4,
  menu: ["Menu", "Menu", "Menu", "القائمة"] as T4,
  sessionNote: ["Panier sauvegardé f had la session. L'API ma khdamatch daba.", "Panier sauvegardé pour cette session. L'API est indisponible pour le moment.", "Cart saved for this session. The API is unavailable right now.", "تم حفظ السلة لهذه الجلسة. الخدمة غير متوفرة حالياً."] as T4,
  giftTitle: ["Gift VIP SKN", "Cadeau VIP SKN", "SKN VIP Gift", "هدية SKN"] as T4,
  giftSub: ["Kol commande kat9arrebk l cadeau dyalek. Total dyal panier kayt7sab f had l'objectif.", "Chaque commande vous rapproche de votre cadeau. Le total du panier compte pour cet objectif.", "Every order brings you closer to your gift. Your cart total counts toward this goal.", "كل طلب يقرّبكِ من هديتكِ. مجموع السلة يُحتسب لهذا الهدف."] as T4,
  giftReached: ["Mabrouk! Rbehti Gift VIP gratuit!", "Bravo ! Vous avez gagné le Cadeau VIP gratuit !", "Congratulations! You've won the free VIP Gift!", "مبروك! ربحتِ هدية VIP مجانية!"] as T4,
  giftFreeDelivery: ["+ Livraison gratuite f had l'objectif", "+ Livraison gratuite à cet objectif", "+ Free delivery at this goal", "+ توصيل مجاني عند هذا الهدف"] as T4,
  giftProgressLabel: ["Progression cadeau", "Progression cadeau", "Gift progress", "تقدّم الهدية"] as T4,
  giftInCart: ["Gift VIP OFFERT - 0 DH", "Cadeau VIP OFFERT - 0 DH", "VIP Gift FREE - 0 DH", "هدية VIP مجانية - 0 درهم"] as T4,
  giftMilestone: ["Cadeau débloqué", "Cadeau débloqué", "Gift unlocked", "تم فتح الهدية"] as T4,
  giftLocked: ["Pas encore débloqué", "Pas encore débloqué", "Not unlocked yet", "لم تُفتح بعد"] as T4,
  autoRotate: ["Rotation auto", "Rotation auto", "Auto-rotate", "تدوير تلقائي"] as T4,
  dragHintModal: ["Jbed b se3bek bach dor tswira", "Faites glisser pour faire tourner la photo", "Drag to spin the photo", "اسحبي بإصبعكِ لتدوير الصورة"] as T4,
  angleLabel: ["Angle", "Angle", "Angle", "الزاوية"] as T4,
  backToCollection: ["Rje3 l Collection", "Retour à la Collection", "Back to Collection", "عودي إلى التشكيلة"] as T4,
  addToCartToast: ["Zedna «", "Nous avons ajouté «", "We added «", "أضفنا «"] as T4,
  inYourCart: ["» f panier dyalek", "» à votre panier", "» to your cart", "» إلى سلّتكِ"] as T4,
  langLabel: ["Langue / Lougha", "Langue", "Language", "اللغة"] as T4,
  announcement: ["FREE GIFT f 1500 DH+ • Livraison partout au Maroc • Paiement à la livraison", "CADEAU GRATUIT dès 1500 DH • Livraison partout au Maroc • Paiement à la livraison", "FREE GIFT over 1500 DH • Delivery all over Morocco • Cash on delivery", "هدية مجانية فوق 1500 درهم • توصيل في كل المغرب • الدفع عند التسليم"] as T4,
  countdownLabel: ["Solde kayssali f :", "La solde se termine dans :", "Sale ends in:", "التخفيض ينتهي في:"] as T4,
  searchPlaceholder: ["Qelleb 3la produit… (ex: Black, Pearl, Gold)", "Rechercher un produit… (ex : Black, Pearl, Gold)", "Search products… (e.g. Black, Pearl, Gold)", "ابحثي عن منتج… (مثلاً: أسود، لؤلؤ، ذهبي)"] as T4,
  sortLabel: ["Trier :", "Trier :", "Sort by:", "رتّبي حسب:"] as T4,
  sortFeatured: ["Sélection", "Sélection", "Featured", "مميز"] as T4,
  sortPriceLow: ["Prix : croissant", "Prix : croissant", "Price: low to high", "السعر: من الأقل"] as T4,
  sortPriceHigh: ["Prix : décroissant", "Prix : décroissant", "Price: high to low", "السعر: من الأعلى"] as T4,
  sortDiscount: ["Plus grande solde", "Plus grande réduction", "Biggest sale", "أكبر تخفيض"] as T4,
  quickView: ["Quick View", "Aperçu rapide", "Quick View", "عرض سريع"] as T4,
  wishlistLabel: ["Favoris", "Favoris", "Wishlist", "المفضلة"] as T4,
  wishlistOnly: ["Ghir favoris", "Favoris uniquement", "Wishlist only", "المفضلة فقط"] as T4,
  wishlistEmpty: ["Mazal ma 3ndekch favoris. Diri 3la chi pièce.", "Vous n'avez pas encore de favoris. Touchez le coeur sur une pièce.", "No favourites yet. Tap the heart on a piece you love.", "لا توجد مفضلة بعد. اضغطي على القلب على قطعة تحبينها."] as T4,
  addedWishlist: ["Zedna l favoris", "Ajouté aux favoris", "Added to wishlist", "أُضيفت إلى المفضلة"] as T4,
  removedWishlist: ["7yedna mn favoris", "Retiré des favoris", "Removed from wishlist", "أُزيلت من المفضلة"] as T4,
  recentlyViewed: ["Chfti 9bel — Recently viewed", "Vus récemment", "Recently viewed", "شاهدتِ مؤخراً"] as T4,
  clearFilters: ["Effacer filtres", "Effacer les filtres", "Clear filters", "مسح الفلاتر"] as T4,
  noResults: ["Ma l9ina walou b had recherche.", "Aucun résultat pour cette recherche.", "No results for this search.", "لا نتائج لهذا البحث."] as T4,
  noResultsHint: ["Jrebbi kelma khra wla bdel catégorie.", "Essayez un autre mot ou changez de catégorie.", "Try another word or change category.", "جرّبي كلمة أخرى أو غيّري الفئة."] as T4,
  statsClients: ["+1200 clientes", "+1200 clientes", "+1,200 happy clients", "+1200 زبونة سعيدة"] as T4,
  statsClientsSub: ["Kayti9o fina f l'Maghrib", "Elles nous font confiance au Maroc", "Trust us across Morocco", "يثقن بنا في المغرب"] as T4,
  statsRating: ["4.9 / 5", "4,9 / 5", "4.9 / 5", "4.9 / 5"] as T4,
  statsRatingSub: ["Moyenne dyal avis", "Note moyenne des avis", "Average review rating", "متوسط تقييم الآراء"] as T4,
  statsDelivery: ["Livraison 24–48h", "Livraison 24–48h", "Delivery 24–48h", "توصيل 24–48 ساعة"] as T4,
  statsDeliverySub: ["Partout f l'Maghrib", "Partout au Maroc", "All over Morocco", "في جميع أنحاء المغرب"] as T4,
  statsPayment: ["Paiement à la livraison", "Paiement à la livraison", "Cash on delivery", "الدفع عند التسليم"] as T4,
  statsPaymentSub: ["Bla stress, khlessi mli tweslek", "Sans stress, payez à la réception", "No stress — pay when it arrives", "دون قلق، ادفعي عند الاستلام"] as T4,
  freeGiftMini: ["Free Gift", "Cadeau gratuit", "Free Gift", "هدية مجانية"] as T4,
  giftMiniSub: ["F 1500 DH+", "Dès 1500 DH", "Over 1500 DH", "فوق 1500 درهم"] as T4,
  ratingMini: ["4.9 • +1200 avis", "4,9 • +1200 avis", "4.9 • 1,200+ reviews", "4.9 • +1200 رأي"] as T4,
  instaTitle: ["@hiya.skn 3la Instagram", "@hiya.skn sur Instagram", "@hiya.skn on Instagram", "@hiya.skn على إنستغرام"] as T4,
  instaSub: ["Tagina f tsawrek #hiyaskn", "Taguez-nous sur vos photos #hiyaskn", "Tag us in your photos #hiyaskn", "أشيري إلينا في صوركِ #hiyaskn"] as T4,
  newsletterTitle: ["Get 10% off — Newsletter", "−10% — Newsletter", "Get 10% off", "احصلي على خصم 10%"] as T4,
  newsletterDesc: ["Sifti email dyalek w nakhdo 10% off f commande jaya.", "Envoyez votre e-mail et recevez −10% sur votre prochaine commande.", "Send your email and get 10% off your next order.", "أرسلي بريدكِ واحصلي على خصم 10% في طلبكِ القادم."] as T4,
  newsletterPlaceholder: ["Email dyalek…", "Votre e-mail…", "Your email…", "بريدكِ الإلكتروني…"] as T4,
  newsletterBtn: ["Sifti", "Envoyer", "Send", "أرسلي"] as T4,
  newsletterThanks: ["Choukran! 10% off ghadi yjik f email dyalek", "Merci ! Votre −10% arrive par e-mail", "Thank you! Your 10% off is on its way", "شكراً! خصم 10% في طريقه إلى بريدكِ"] as T4,
  newsletterError: ["3afak, ktebi email s7i7.", "Veuillez entrer un e-mail valide.", "Please enter a valid email.", "من فضلكِ أدخلي بريداً صحيحاً."] as T4,
  paymentsTitle: ["Paiement", "Paiement", "Payment", "الدفع"] as T4,
  homeNav: ["Home", "Accueil", "Home", "الرئيسية"] as T4,
  shopNav: ["Shop", "Boutique", "Shop", "المتجر"] as T4,
  langNav: ["Langue", "Langue", "Language", "اللغة"] as T4,
  prevReview: ["Avis précédent", "Avis précédent", "Previous review", "الرأي السابق"] as T4,
  nextReview: ["Avis suivant", "Avis suivant", "Next review", "الرأي التالي"] as T4,
  filterGlasses: ["Lunettes", "Lunettes", "Sunglasses", "نظارات"] as T4,
  filterNecklaces: ["Colliers", "Colliers", "Necklaces", "قلائد"] as T4,
  filterEarrings: ["Boucles", "Boucles", "Earrings", "أقراط"] as T4,
  filterBracelets: ["Bracelets", "Bracelets", "Bracelets", "أساور"] as T4,
  filterSets: ["Sets", "Sets", "Sets", "أطقم"] as T4,
  comingCat: ["Had catégorie jaya 9rib — sifti tsawer f WhatsApp.", "Cette catégorie arrive bientôt — envoyez vos photos sur WhatsApp.", "This category is coming soon — send photos on WhatsApp.", "هذه الفئة قادمة قريباً — أرسلي الصور عبر واتساب."] as T4,
  giftUnlockedBanner: ["Gift VIP débloqué !", "Cadeau VIP débloqué !", "VIP Gift unlocked!", "تم فتح هدية VIP!"] as T4,
};

type Product = { id:string; cat:"MEN"|"CHAINS"; name:T4; tagline:T4; price:number; old:number; stock:number; sizes:string[]; img:string; desc:T4; bio:T4; badge:string; };
const PRODUCTS: Product[] = [
  { id:"black-square-gold", cat:"MEN", name:["SKN Black Square Gold","SKN Black Square Gold","SKN Black Square Gold","SKN مربع أسود ذهبي"], tagline:["Carré noir + charnières dorées, verre gris","Carré noir + charnières dorées, verre gris","Black square + gold hinges, grey lens","مربع أسود + مفصلات ذهبية، عدسة رمادية"], price:289, old:389, stock:7, sizes:["S","M","L"], img:img14, desc:["Carré noir + charnières dorées, verre gris. Classique, moderne, w SKN.","Carré noir + charnières dorées, verre gris. Classique, moderne et SKN.","Black square + gold hinges, grey lens. Classic, modern and SKN.","مربع أسود + مفصلات ذهبية، عدسة رمادية. كلاسيكي وعصري وSKN."], bio:["Carré noir li kayban luxe w qwi. Verre gris kay7mi mn chems bla ma ybedel l'alwan, charnières dorées kay3tiw détail prestige, w finition soignée. L'choix l'amane ila bghiti pièce wa7da li katjawbek f kol blassa — classique, moderne, w SKN.","Un carré noir qui semble luxe et fort. Verre gris qui protège du soleil sans changer les couleurs, charnières dorées qui ajoutent un détail prestige et finition soignée. Le choix sûr si vous voulez une seule pièce qui vous suit partout — classique, moderne et SKN.","A black square that looks luxe and strong. A grey lens that protects from the sun without changing colours, gold hinges that add a prestige detail and a careful finish. The safe choice if you want one piece that follows you everywhere — classic, modern and SKN.","مربع أسود يبدو فاخراً وقوياً. عدسة رمادية تحمي من الشمس دون تغيير الألوان، ومفصلات ذهبية تضيف تفصيل فخامة، ولمسة متقنة. الخيار الآمن إن أردت قطعة واحدة ترافقك في كل مكان — كلاسيكي وعصري وSKN."], badge:"BEST SELLER" },
  { id:"blue-hexagon-gold", cat:"MEN", name:["SKN Blue Hexagon Gold","SKN Blue Hexagon Gold","SKN Blue Hexagon Gold","SKN سداسي أزرق ذهبي"], tagline:["Verre bleu hexagonal + doré, branches tortoise","Verre bleu hexagonal + doré, branches écaille","Blue hexagonal lens + gold, tortoise arms","عدسة سداسية زرقاء + ذهبي، أذرع صدفية"], price:329, old:429, stock:5, sizes:["S","M","L"], img:img12, desc:["Bleu hexagonal + doré, branches tortoise. Luxe futuriste li kaytl3ab 3la l'détail.","Bleu hexagonal + doré, branches écaille. Un luxe futuriste plein de détails.","Blue hexagonal + gold, tortoise arms. Futuristic luxe, full of detail.","سداسي أزرق + ذهبي، أذرع صدفية. فخامة مستقبلية مليئة بالتفاصيل."], bio:["Pièce futuriste li katban luxe mn b3id. Verre bleu hexagonal kaylm3 f chems, cadre doré nadif, w branches tortoise kay3tiw charme classique. Look li kayjme3 bin l'mostaqbal w l'prestige — ila bghiti tbane différent, hada howa l'choix dyalek.","Une pièce futuriste qui se voit luxe de loin. Verre bleu hexagonal lumineux, monture dorée nette et branches écaille au charme classique. Un look qui unit futur et prestige — si vous voulez vous démarquer, c'est votre choix.","A futuristic piece that reads luxe from far away. A luminous blue hexagonal lens, a clean gold frame and tortoise arms with classic charm. A look that brings future and prestige together — if you want to stand out, this is your choice.","قطعة مستقبلية تبدو فاخرة من بعيد. عدسة سداسية زرقاء مشعّة، وإطار ذهبي نظيف، وأذرع صدفية بسحر كلاسيكي. إطلالة تجمع بين المستقبل والفخامة — إن أردت أن تتميز، فهذا هو اختيارك."], badge:"LIMITED" },
  { id:"gold-shield-brown", cat:"MEN", name:["SKN Gold Shield Brown","SKN Gold Shield Brown","SKN Gold Shield Brown","SKN درع ذهبي بني"], tagline:["Cadre shield doré + verre marron","Monture shield dorée + verre marron","Gold shield frame + brown lens","إطار درع ذهبي + عدسة بنية"], price:299, old:399, stock:6, sizes:["S","M","L"], img:img13, desc:["Shield doré + verre marron. Bold, moderne, w kaylm3.","Shield doré + verre marron. Audacieux, moderne et lumineux.","Gold shield + brown lens. Bold, modern and bright.","درع ذهبي + عدسة بنية. جريء وعصري ومشرق."], bio:["Shield doré li kay7mi w kaylm3. Verre marron dafi kayrattab l'chems, cadre doré qwi, w finition nadifa. Look bold w moderne, mzyan l nhar w l'sorties — pièce li kat3ti l'wajh présence.","Un shield doré qui protège et qui brille. Verre marron chaud qui adoucit le soleil, monture dorée forte et finition nette. Un look audacieux et moderne, parfait pour le jour et les sorties — une pièce qui donne de la présence au visage.","A gold shield that protects and shines. A warm brown lens that softens the sun, a strong gold frame and a clean finish. A bold, modern look, great for daytime and outings — a piece that gives the face real presence.","درع ذهبي يحمي ويلمع. عدسة بنية دافئة تُلطف الشمس، وإطار ذهبي قوي، ولمسة نظيفة. إطلالة جريئة وعصرية، رائعة للنهار والخروجات — قطعة تمنح الوجه حضوراً حقيقياً."], badge:"NEW" },
  { id:"tortoise-gold-square", cat:"MEN", name:["SKN Tortoise Gold Square","SKN Tortoise Gold Square","SKN Tortoise Gold Square","SKN مربع صدفي ذهبي"], tagline:["Tortoise + doré, verre clair","Écaille + doré, verre clair","Tortoise + gold, clear lens","صدفي + ذهبي، عدسة شفافة"], price:249, old:349, stock:7, sizes:["S","M","L"], img:img1, desc:["Tortoise + doré, verre clair. Look luxe, classique w bold.","Écaille + doré, verre clair. Un look luxe, classique et audacieux.","Tortoise + gold, clear lens. A luxe, classic and bold look.","صدفي + ذهبي، عدسة شفافة. إطلالة فاخرة وكلاسيكية وجريئة."], bio:["Hada howa l'style li kayban luxe bla ma yghawet. Tortoise dafi, cadre doré nadif, w verre clair kaykhalli l'3inin ybano. Katmchi m3a kolchi — sortie, khadma, w tsawer. Pièce li kat3ti l'look dyalek prestige f kol nhar.","C'est le style qui semble luxe sans en faire trop. Écaille chaude, monture dorée nette et verre clair qui laisse voir les yeux. Il va avec tout — sortie, travail et photos. Une pièce qui donne du prestige à votre look chaque jour.","This is the style that looks luxe without shouting. Warm tortoise, a clean gold frame and a clear lens that lets the eyes show. It goes with everything — outings, work and photos. A piece that gives your look prestige every day.","هذا هو الأسلوب الذي يبدو فاخراً دون مبالغة. صدفي دافئ، وإطار ذهبي نظيف، وعدسة شفافة تُظهر العينين. يناسب كل شيء — الخروجات والعمل والصور. قطعة تمنح إطلالتكِ فخامة كل يوم."], badge:"SOLDE" },
  { id:"aviator-silver", cat:"MEN", name:["SKN Aviator Silver","SKN Aviator Silver","SKN Aviator Silver","SKN طيار فضي"], tagline:["Aviateur argenté, dégradé noir","Aviateur argenté, dégradé noir","Silver aviator, black gradient","طيار فضي، تدرّج أسود"], price:229, old:319, stock:8, sizes:["S","M","L"], img:img2, desc:["Aviateur argenté, verre dégradé noir. Allure cinéma.","Aviateur argenté, verre dégradé noir. Une allure cinéma.","Silver aviator, black gradient lens. Cinema allure.","طيار فضي، عدسة متدرجة سوداء. إطلالة سينمائية."], bio:["Aviateur li 3omro ma kaymout. Argenté nadif, verre dégradé noir kay7mi mn chems w kay3ti l'look dyalek allure dyal cinéma. Khaffaf, confortable, w kayban mzyan f kol tsawira.","Un aviateur qui ne se démode jamais. Argenté net, verre dégradé noir qui protège du soleil et donne une allure cinéma. Léger, confortable et superbe sur chaque photo.","An aviator that never goes out of style. Clean silver, a black gradient lens that protects from the sun and gives a cinema allure. Light, comfortable and great in every photo.","طيار لا يخرج عن الموضة أبداً. فضي نظيف، وعدسة متدرجة سوداء تحمي من الشمس وتمنح إطلالة سينمائية. خفيف ومريح ورائع في كل صورة."], badge:"SOLDE" },
  { id:"round-gold-black", cat:"MEN", name:["SKN Round Gold Black","SKN Round Gold Black","SKN Round Gold Black","SKN دائري ذهبي أسود"], tagline:["Rond doré, verre noir","Rond doré, verre noir","Round gold, black lens","دائري ذهبي، عدسة سوداء"], price:269, old:379, stock:5, sizes:["S","M","L"], img:img3, desc:["Rond doré, verre noir. Élégant, différent, w kaytl3ab 3la l'détail.","Rond doré, verre noir. Élégant, différent et plein de détails.","Round gold, black lens. Elegant, different and full of detail.","دائري ذهبي، عدسة سوداء. أنيق ومختلف ومليء بالتفاصيل."], bio:["Forme ronde li kat3ti l'wajh charme khass. Doré nadif, verre noir 3amiq, w finition soignée. Ila bghiti tbane différent bla ma tbalegh, hada howa l'choix dyalek.","Une forme ronde qui donne au visage un charme particulier. Doré net, verre noir profond et finition soignée. Si vous voulez vous démarquer sans en faire trop, c'est votre choix.","A round shape that gives the face a special charm. Clean gold, deep black lens and a careful finish. If you want to stand out without overdoing it, this is your choice.","شكل دائري يمنح الوجه سحراً خاصاً. ذهبي نظيف، وعدسة سوداء عميقة، ولمسة متقنة. إن أردت أن تتميز دون مبالغة، فهذا هو اختيارك."], badge:"SOLDE" },
  { id:"brown-gold-classic", cat:"MEN", name:["SKN Brown Gold Classic","SKN Brown Gold Classic","SKN Brown Gold Classic","SKN بني ذهبي كلاسيكي"], tagline:["Dégradé marron + doré","Dégradé marron + doré","Brown gradient + gold","تدرّج بني + ذهبي"], price:259, old:359, stock:6, sizes:["S","M","L"], img:img4, desc:["Marron dégradé + doré. Classique li kaymchi m3a kolchi.","Marron dégradé + doré. Un classique qui va avec tout.","Brown gradient + gold. A classic that goes with everything.","تدرّج بني + ذهبي. كلاسيكي يناسب كل شيء."], bio:["Classique li kaymchi m3a kolchi. Marron dégradé dafi, cadre doré, w confort li kaykhallik tlabso nhar kamel. L'choix l'amane ila bghiti pièce wa7da li katjawbek f kol blassa.","Un classique qui va avec tout. Marron dégradé chaud, monture dorée et un confort qui permet de le porter toute la journée. Le choix sûr si vous voulez une seule pièce qui vous suit partout.","A classic that goes with everything. Warm brown gradient, gold frame and comfort that lets you wear it all day. The safe choice if you want one piece that follows you everywhere.","كلاسيكي يناسب كل شيء. تدرّج بني دافئ، وإطار ذهبي، وراحة تسمح بارتدائه طوال اليوم. الخيار الآمن إن أردت قطعة واحدة ترافقك في كل مكان."], badge:"SOLDE" },
  { id:"silver-blue-square", cat:"MEN", name:["SKN Silver Blue Square","SKN Silver Blue Square","SKN Silver Blue Square","SKN مربع فضي أزرق"], tagline:["Argenté, dégradé bleu","Argenté, dégradé bleu","Silver, blue gradient","فضي، تدرّج أزرق"], price:239, old:329, stock:9, sizes:["S","M","L"], img:img5, desc:["Argenté, verre dégradé bleu. Frais, moderne, w kaylm3.","Argenté, verre dégradé bleu. Frais, moderne et lumineux.","Silver, blue gradient lens. Fresh, modern and bright.","فضي، عدسة متدرجة زرقاء. منعش وعصري ومشرق."], bio:["Bleu dégradé kay3ti l'look dyalek touche fraîche w moderne. Cadre argenté khafif, finition nadifa, w style li kayban f chems. Parfait l sif, l'b7ar, w les sorties dyal nhar.","Un dégradé bleu qui donne à votre look une touche fraîche et moderne. Monture argentée légère, finition nette et un style qui se remarque au soleil. Parfait pour l'été, la plage et les sorties de jour.","A blue gradient that gives your look a fresh, modern touch. A light silver frame, clean finish and a style that shows in the sun. Perfect for summer, the beach and daytime outings.","تدرّج أزرق يمنح إطلالتكِ لمسة منعشة وعصرية. إطار فضي خفيف، ولمسة نظيفة، وأسلوب يظهر في الشمس. مثالي للصيف والشاطئ وخروجات النهار."], badge:"SOLDE" },
  { id:"emerald-gold", cat:"MEN", name:["SKN Emerald Gold","SKN Emerald Gold","SKN Emerald Gold","SKN زمردي ذهبي"], tagline:["Verre vert + cadre doré","Verre vert + monture dorée","Green lens + gold frame","عدسة خضراء + إطار ذهبي"], price:279, old:389, stock:4, sizes:["S","M","L"], img:img6, desc:["Verre émeraude + doré. Luxe, rare, w kaytchaf dghya.","Verre émeraude + doré. Luxe, rare et vite remarqué.","Emerald lens + gold. Luxe, rare and quickly noticed.","عدسة زمردية + ذهبي. فخامة ونُدرة وتُلاحظ بسرعة."], bio:["Emeraude li kaykhalli ga3 l'3inin 3lik. Vert 3amiq, cadre doré luxe, w présence li ma katnsach. Pièce limitée — ila 3jbek, 3jli 9bl ma ysali, 7it stock dyalo 9lil.","Un émeraude qui attire tous les regards. Vert profond, monture dorée luxe et une présence inoubliable. Pièce limitée — si elle vous plaît, dépêchez-vous avant rupture, son stock est faible.","An emerald that draws every eye. Deep green, luxe gold frame and an unforgettable presence. Limited piece — if you love it, hurry before it's gone, its stock is low.","زمردي يجذب كل الأنظار. أخضر عميق، وإطار ذهبي فاخر، وحضور لا يُنسى. قطعة محدودة — إن أعجبتك، سارع قبل أن تنتهي، فمخزونها قليل."], badge:"LIMITÉ" },
  { id:"black-orange-night", cat:"MEN", name:["SKN Black Orange Night","SKN Black Orange Night","SKN Black Orange Night","SKN أسود برتقالي ليلي"], tagline:["Noir + verre orange","Noir + verre orange","Black + orange lens","أسود + عدسة برتقالية"], price:219, old:299, stock:10, sizes:["S","M","L"], img:img7, desc:["Cadre noir + verre orange. Bold, night, w style qwi.","Cadre noir + verre orange. Audacieux, nuit et style fort.","Black frame + orange lens. Bold, night and strong style.","إطار أسود + عدسة برتقالية. جريء وليلي وأسلوب قوي."], bio:["Night look li kayban qwi. Noir 3amiq, verre orange kaylm3 f lil, w caractère li kaykhalli l'look dyalek ytfakkar. L'choix dyal li kaybghiw ybano bold bla ma yhadro bzzaf.","Un look nuit qui s'impose. Noir profond, verre orange qui brille la nuit et un caractère qui rend votre look mémorable. Le choix de ceux qui veulent s'affirmer sans trop parler.","A night look that stands strong. Deep black, an orange lens that glows at night and character that makes your look memorable. The choice for those who want to look bold without saying much.","إطلالة ليلية تفرض نفسها. أسود عميق، وعدسة برتقالية تلمع ليلاً، وشخصية تجعل إطلالتكِ لا تُنسى. اختيار من يريدون أن يبدوا جريئين دون كلام كثير."], badge:"SOLDE" },
  { id:"black-classic-box", cat:"MEN", name:["SKN Black Classic + Box","SKN Black Classic + Box","SKN Black Classic + Box","SKN أسود كلاسيكي + علبة"], tagline:["Noir classique + boîte SKN","Noir classique + boîte SKN","Black classic + SKN box","أسود كلاسيكي + علبة SKN"], price:299, old:399, stock:6, sizes:["S","M","L"], img:img8, desc:["Noir classique + boîte / étui marron SKN. L'icône dyal SKN.","Noir classique + boîte / étui marron SKN. L'icône de SKN.","Black classic + SKN brown case / box. The SKN icon.","أسود كلاسيكي + علبة / حافظة بنية SKN. أيقونة SKN."], bio:["Hadi hiya l pièce li kay3arfo biha SKN. Noir classique nadif, finition soignée, w boîte / étui marron SKN li kayj3al l'ouverture dyalo moment bo7do. Cadeau parfait, w l'choix l'amane ila bghiti pièce wa7da li katjawbek f kol blassa.","C'est la pièce qui fait connaître SKN. Noir classique net, finition soignée et boîte / étui marron SKN qui fait de l'ouverture un moment à part entière. Cadeau parfait et choix sûr si vous voulez une pièce qui vous suit partout.","This is the piece SKN is known for. Clean classic black, careful finish and the SKN brown case / box that turns opening it into a moment of its own. A perfect gift and a safe choice if you want one piece that follows you everywhere.","هذه هي القطعة التي تُعرف بها SKN. أسود كلاسيكي نظيف، ولمسة متقنة، وعلبة / حافظة بنية SKN تجعل فتحها لحظة بحد ذاتها. هدية مثالية وخيار آمن إن أردت قطعة واحدة ترافقك في كل مكان."], badge:"BEST SELLER" },
  { id:"grey-gold-square", cat:"MEN", name:["SKN Grey Gold Square","SKN Grey Gold Square","SKN Grey Gold Square","SKN مربع رمادي ذهبي"], tagline:["Gris + doré, branches grises","Gris + doré, branches grises","Grey + gold, grey arms","رمادي + ذهبي، أذرع رمادية"], price:249, old:349, stock:7, sizes:["S","M","L"], img:img9, desc:["Verre gris + doré, branches grises. Moderne w nadif.","Verre gris + doré, branches grises. Moderne et net.","Grey lens + gold, grey arms. Modern and clean.","عدسة رمادية + ذهبي، أذرع رمادية. عصري ونظيف."], bio:["Grey + gold, l'mélange li kaymchi m3a kolchi. Verre gris kay7mi mn chems bla ma ybedel l'alwan, cadre doré kay3ti prestige, w branches grises kaykammlo l'look b style nadif w moderne.","Gris + doré, le mélange qui va avec tout. Verre gris qui protège du soleil sans changer les couleurs, monture dorée qui donne du prestige et branches grises qui complètent le look avec un style net et moderne.","Grey + gold, the blend that goes with everything. A grey lens that protects from the sun without changing colours, a gold frame that gives prestige and grey arms that finish the look with a clean, modern style.","رمادي + ذهبي، المزيج الذي يناسب كل شيء. عدسة رمادية تحمي من الشمس دون تغيير الألوان، وإطار ذهبي يمنح الفخامة، وأذرع رمادية تُكمل الإطلالة بأسلوب نظيف وعصري."], badge:"SOLDE" },
  { id:"black-grey-triangle", cat:"MEN", name:["SKN Black Grey Triangle","SKN Black Grey Triangle","SKN Black Grey Triangle","SKN أسود رمادي مثلث"], tagline:["Noir + gris, logo triangle SKN","Noir + gris, logo triangle SKN","Black + grey, SKN triangle logo","أسود + رمادي، شعار SKN المثلث"], price:239, old:329, stock:8, sizes:["S","M","L"], img:img10, desc:["Noir + gris, logo triangle SKN. Signature li katban.","Noir + gris, logo triangle SKN. Une signature qui se voit.","Black + grey, SKN triangle logo. A signature that shows.","أسود + رمادي، شعار SKN المثلث. توقيع يظهر."], bio:["Signature SKN li katban dghya. Noir + gris, logo triangle SKN, w style nadif li kaymchi m3a kolchi. Pièce li kat3ti l'look dyalek identité — kat3raf blli hiya SKN mn b3id.","Une signature SKN qui se voit vite. Noir + gris, logo triangle SKN et un style net qui va avec tout. Une pièce qui donne à votre look une identité — on reconnaît SKN de loin.","A SKN signature that shows fast. Black + grey, the SKN triangle logo and a clean style that goes with everything. A piece that gives your look an identity — you can spot SKN from far away.","توقيع SKN يظهر بسرعة. أسود + رمادي، وشعار SKN المثلث، وأسلوب نظيف يناسب كل شيء. قطعة تمنح إطلالتكِ هوية — تعرف SKN من بعيد."], badge:"SOLDE" },
  { id:"pearl-chain", cat:"CHAINS", name:["Pearl Glasses Chain","Chaîne Lunettes Perles","Pearl Glasses Chain","سلسلة نظارات لؤلؤ"], tagline:["Perles blanches + doré","Perles blanches + doré","White pearls + gold","لؤلؤ أبيض + ذهبي"], price:149, old:199, stock:8, sizes:["Standard","Long"], img:img11, desc:["Perles blanches, finition dorée. Kat3ti l'look dyalek touche royale.","Perles blanches, finition dorée. Elle donne à votre look une touche royale.","White pearls, gold finish. It gives your look a royal touch.","لؤلؤ أبيض، لمسة ذهبية. تمنح إطلالتكِ لمسة ملكية."], bio:["Hadi l pièce li bdat kolchi. Perles douces katlm3o b 7ala, w finition dorée kat3ti l'look dyalek prestige bla ma tbalghi. Katmchi m3a lunettes dyalek, m3a hijab, w m3a kolchi.","C'est la pièce qui a tout commencé. Des perles douces et lumineuses, une finition dorée qui donne du prestige sans en faire trop. Elle accompagne vos lunettes, votre hijab et toutes vos tenues.","This is the piece that started it all. Soft, luminous pearls and a gold finish that adds prestige without overdoing it. It goes with your glasses, your hijab, and every outfit.","هذه هي القطعة التي بدأ بها كل شيء. لآلئ ناعمة ومضيئة، ولمسة ذهبية تمنح الفخامة دون مبالغة. ترافق نظاراتكِ وحجابكِ وكل إطلالاتكِ."], badge:"BEST SELLER" },
];
const sizeExtraFor = (p: Product, size: string) => { const idx = p.sizes.indexOf(size); return idx <= 0 ? 0 : idx * 20; };
const priceFor = (p: Product, size: string) => p.price + sizeExtraFor(p, size);
const oldFor = (p: Product, size: string) => p.old + sizeExtraFor(p, size);
const GIFT_TIERS = [
  { threshold:500, icon:"pouch", name:["Mini Gift — Pochette","Mini cadeau — Pochette","Mini Gift — Pouch","هدية صغيرة — حقيبة"] as T4, desc:["Pochette zwina l bijoux dyalek.","Une jolie pochette pour vos bijoux.","A lovely pouch for your jewellery.","حقيبة جميلة لمجوهراتكِ."] as T4 },
  { threshold:1000, icon:"chain", name:["Gift — Chaîne Cadeau","Cadeau — Chaîne offerte","Gift — Gift Chain","هدية — سلسلة مهداة"] as T4, desc:["Chaîne cadeau katlm3 m3a collection dyalek.","Une chaîne offerte qui brille avec votre collection.","A gift chain that shines with your collection.","سلسلة مهداة تلمع مع تشكيلتكِ."] as T4 },
  { threshold:1500, icon:"crown", name:["BIG Gift VIP — Set Cadeau","GRAND Cadeau VIP — Set offert","BIG VIP Gift — Gift Set","هدية VIP الكبرى — طقم مهداة"] as T4, desc:["Set cadeau + livraison gratuite.","Set cadeau + livraison gratuite.","Gift set + free delivery.","طقم هدية + توصيل مجاني."] as T4 },
];
const FAQS: {q:T4;a:T4}[] = [
  { q:["Kifach ncommandi ?","Comment commander ?","How do I order ?","كيف أطلب؟"], a:["Khtari produit + taille, zidih l panier, w sifti commande dyalek f WhatsApp. Njawbek b confirmation w détails dyal tawsil.","Choisissez un produit et une taille, ajoutez-le au panier, puis envoyez votre commande sur WhatsApp. Nous répondons avec la confirmation et les détails de livraison.","Choose a product and size, add it to your cart, then send your order on WhatsApp. We reply with confirmation and delivery details.","اختاري منتجاً ومقاساً، وأضيفيه إلى السلة، ثم أرسلي طلبكِ عبر واتساب. نجيبكِ بالتأكيد وتفاصيل التوصيل."] },
  { q:["Ch7al kaydir tawsil ? W fin katwslo ?","Combien coûte la livraison ? Où livrez-vous ?","How much is delivery? Where do you deliver?","كم ثمن التوصيل؟ وأين توصّلون؟"], a:["Tawsil partout f l'Maghrib. L'modda w prix dyal tawsil kaytbedlo 7asab mdina — sifti lina mdina dyalek f WhatsApp w n3tiwek détails.","Livraison partout au Maroc. Le délai et le prix varient selon la ville — envoyez-nous votre ville sur WhatsApp et nous vous donnerons les détails.","Delivery all over Morocco. Time and price vary by city — send us your city on WhatsApp and we will share the details.","التوصيل في جميع أنحاء المغرب. المدة والثمن يختلفان حسب المدينة — أرسلي لنا مدينتكِ عبر واتساب وسنعطيكِ التفاصيل."] },
  { q:["Wach kayn retour / échange ?","Y a-t-il un retour / échange ?","Is there a return / exchange?","هل يوجد إرجاع أو استبدال؟"], a:["Ila produit fih défaut, 3lmina f 24h b tsawer. Nchoufo m3ak échange wla solution.","Si le produit présente un défaut, prévenez-nous sous 24h avec des photos. Nous verrons avec vous un échange ou une solution.","If a product has a defect, tell us within 24h with photos. We will find an exchange or a solution with you.","إذا كان في المنتج عيب، أخبرينا خلال 24 ساعة مع صور. سنبحث معكِ عن استبدال أو حل."] },
  { q:["Les lunettes dyalkom 7a9i9iya ?","Vos lunettes sont-elles de qualité ?","Are your sunglasses good quality?","هل النظارات لديكم ذات جودة؟"], a:["Lunettes de qualité, finition dorée soignée. Kol produit kaytverifia 9bl ma ytsift.","Lunettes de qualité, finition dorée soignée. Chaque produit est vérifié avant l'envoi.","Quality sunglasses, carefully finished in gold. Every product is checked before shipping.","نظارات ذات جودة، ولمسة ذهبية متقنة. كل منتج يُفحص قبل الإرسال."] },
  { q:["Kifach nkhallas ?","Comment payer ?","How do I pay?","كيف أدفع؟"], a:["Paiement à la livraison wla par arrangement f WhatsApp — li ysahhal 3lik.","Paiement à la livraison ou selon un arrangement sur WhatsApp — ce qui vous arrange.","Cash on delivery or by arrangement on WhatsApp — whichever suits you.","الدفع عند التسليم أو باتفاق عبر واتساب — ما يناسبكِ."] },
];
const FEATURES = [
  { icon:"gem", title:["Qualité dorée","Qualité dorée","Golden quality","جودة ذهبية"] as T4, desc:["Finition dorée soignée, perles brillantes, vérification 9bl l'envoi.","Finition dorée soignée, perles brillantes, vérification avant l'envoi.","Careful gold finish, radiant pearls, checked before shipping.","لمسة ذهبية متقنة، لآلئ مشعّة، وفحص قبل الإرسال."] as T4 },
  { icon:"truck", title:["Livraison rapide","Livraison rapide","Fast delivery","توصيل سريع"] as T4, desc:["Tawsil partout f l'Maghrib. Suivi m3ak f WhatsApp 7ta twasslek.","Livraison partout au Maroc. Suivi avec vous sur WhatsApp jusqu'à l'arrivée.","Delivery all over Morocco. Tracked with you on WhatsApp until it arrives.","التوصيل في جميع أنحاء المغرب. متابعة معكِ عبر واتساب حتى يصلكِ."] as T4 },
  { icon:"check", title:["Prix solde","Prix soldés","Sale prices","أسعار التخفيض"] as T4, desc:["Prix clairs, solde 7a9i9i, bla surprise. L'qualité b prix li ynasbek.","Prix clairs, vraies soldes, sans surprise. La qualité à un prix qui vous convient.","Clear prices, real sale, no surprises. Quality at a price that suits you.","أسعار واضحة، تخفيضات حقيقية، دون مفاجآت. الجودة بسعر يناسبكِ."] as T4 },
];
const STEPS = [
  { n:"01", title:["Khtari & Zidi","Choisissez & ajoutez","Choose & add","اختاري وأضيفي"] as T4, desc:["Khtari produit, taille w quantité. Zidih l panier dyalek.","Choisissez un produit, une taille et une quantité. Ajoutez-le à votre panier.","Choose a product, size and quantity. Add it to your cart.","اختاري منتجاً ومقاساً وكمية. أضيفيه إلى سلّتكِ."] as T4 },
  { n:"02", title:["Sifti f WhatsApp","Envoyez sur WhatsApp","Send on WhatsApp","أرسلي عبر واتساب"] as T4, desc:["Sifti commande dyalek. Njawbek b confirmation w tawsil.","Envoyez votre commande. Nous répondons avec confirmation et livraison.","Send your order. We reply with confirmation and delivery.","أرسلي طلبكِ. نجيبكِ بالتأكيد والتوصيل."] as T4 },
  { n:"03", title:["Twassli & Tfr7i","Recevez & profitez","Receive & enjoy","استلمي واستمتعي"] as T4, desc:["Commande katwsalek, kat7elli boîte luxe, w katlm3i","Votre commande arrive, vous ouvrez la boîte luxe et vous brillez","Your order arrives, you open the luxury box and you shine","يصلكِ الطلب، تفتحين العلبة الفاخرة، وتلمعين"] as T4 },
];
const REVIEWS = [
  { n:"Salma • Casablanca", text:["Black Classic + Box zwin bzzaf. Tawsil rapide, boîte zwina bzzaf. Kan3awd ncommandi inchallah","Le Black Classic + Box est magnifique. Livraison rapide, boîte très jolie. Je commanderai à nouveau inchallah","The Black Classic + Box is beautiful. Fast delivery, very lovely box. I will order again inchallah","الأسود الكلاسيكي + العلبة رائع جداً. توصيل سريع، وعلبة جميلة جداً. سأطلب مرة أخرى إن شاء الله"] as T4 },
  { n:"Yasmine • Rabat", text:["Aviator Silver 3jbni bzzaf. Qualité katban 7a9i9iya, w service f WhatsApp très gentil.","L'Aviator Silver m'a beaucoup plu. La qualité semble authentique et le service sur WhatsApp est très gentil.","I loved the Aviator Silver. The quality feels genuine and the WhatsApp service is very kind.","أعجبني الطيار الفضي كثيراً. الجودة تبدو أصلية، والخدمة عبر واتساب لطيفة جداً."] as T4 },
  { n:"Imane • Marrakech", text:["Chaîne perles kaylm3o f tsawer. Solde 7a9i9i w prix mzyan. Merci SKN","La chaîne en perles brille sur les photos. Vraies soldes et bon prix. Merci SKN","The pearl chain shines in photos. Real sale and good price. Thank you SKN","سلسلة اللؤلؤ تلمع في الصور. تخفيضات حقيقية وسعر مناسب. شكراً SKN"] as T4 },
];

type CartItem = { recordId:string|null; productId:string; size:string; qty:number; };
type WishItem = { recordId:string|null; productId:string; };
type Trail = { id:number; x:number; y:number; size:number; };
type FilterCat = "ALL"|"GLASSES"|"NECKLACES"|"EARRINGS"|"BRACELETS"|"SETS";
type SortMode = "FEATURED"|"PRICE_LOW"|"PRICE_HIGH"|"DISCOUNT";

async function api(action:string, args:any){
  const res = await fetch("actions", { method:"POST", headers:{ "content-type":"application/json" }, body: JSON.stringify({ action, args }) });
  const json = await res.json().catch(()=>({}));
  if(!res.ok || json.error) throw new Error(json.error || "La connexion ma khdamatch. 3awdi 7awli.");
  return json.data;
}

function Stars(){ return <span className="flex items-center gap-0.5 text-[#C9A227]" aria-label="Rated 4.9 out of 5">{[0,1,2,3,4].map(i=><Star key={i} className="h-4 w-4 fill-[#C9A227]" />)}</span>; }
function Sparkle({className, style}:{className?:string; style?:React.CSSProperties}){ return <svg viewBox="0 0 24 24" fill="none" className={className} style={style} aria-hidden="true"><path d="M12 2l1.8 6.2L20 10l-6.2 1.8L12 18l-1.8-6.2L4 10l6.2-1.8L12 2z" fill="currentColor"/></svg>; }

export default function App(){
  const [lang, setLang] = useState<Lang>("EN");
  const L = LIDX[lang];
  const u = (k:keyof typeof UI) => UI[k][L];
  const [loading, setLoading] = useState(0);
  const [introReady, setIntroReady] = useState(false);
  const [entered, setEntered] = useState(false);
  const [introGone, setIntroGone] = useState(false);
  const [trail, setTrail] = useState<Trail[]>([]);
  const trailId = useRef(0);
  const lastTrail = useRef(0);
  const [cartOpen, setCartOpen] = useState(false);
  const [cart, setCart] = useState<CartItem[]>([]);
  const [cartNote, setCartNote] = useState("");
  const [busy, setBusy] = useState(false);
  const [sizes, setSizes] = useState<Record<string,string>>({ "black-square-gold":"M","blue-hexagon-gold":"M","gold-shield-brown":"M","tortoise-gold-square":"M","aviator-silver":"M","round-gold-black":"M","brown-gold-classic":"M","silver-blue-square":"M","emerald-gold":"M","black-orange-night":"M","black-classic-box":"M","grey-gold-square":"M","black-grey-triangle":"M","pearl-chain":"Standard" });
  const [qtys, setQtys] = useState<Record<string,number>>({});
  const [toast, setToast] = useState("");
  const [menuOpen, setMenuOpen] = useState(false);
  const [category, setCategory] = useState<FilterCat>("ALL");
  const [faqOpen, setFaqOpen] = useState<number|null>(0);
  const [showAllFaq, setShowAllFaq] = useState(false);
  const [bioOpen, setBioOpen] = useState<Record<string,boolean>>({});
  const [spinAngles, setSpinAngles] = useState<Record<string,number>>({});
  const [viewer, setViewer] = useState<string|null>(null);
  const [viewerAngle, setViewerAngle] = useState(0);
  const [autoRotate, setAutoRotate] = useState(true);
  const cardDrag = useRef<{id:string;startX:number;startAngle:number}|null>(null);
  const viewerDrag = useRef<{startX:number;startAngle:number}|null>(null);
  const [search, setSearch] = useState("");
  const [sort, setSort] = useState<SortMode>("FEATURED");
  const [wishlist, setWishlist] = useState<WishItem[]>([]);
  const [wishlistOnly, setWishlistOnly] = useState(false);
  const [recently, setRecently] = useState<string[]>([]);
  const [quickView, setQuickView] = useState<string|null>(null);
  const [reviewIdx, setReviewIdx] = useState(0);
  const [reviewPaused, setReviewPaused] = useState(false);
  const [nowMs, setNowMs] = useState(Date.now());
  const [confetti, setConfetti] = useState(false);
  const [newsletterEmail, setNewsletterEmail] = useState("");
  const [newsletterState, setNewsletterState] = useState<"idle"|"sending"|"done"|"error">("idle");
  const [newsletterMsg, setNewsletterMsg] = useState("");
  const prevGift = useRef(false);

  useEffect(()=>{ document.body.dir = lang==="AR" ? "rtl" : "ltr"; document.documentElement.lang = lang==="AR" ? "ar" : lang==="DAR" ? "ary" : lang.toLowerCase(); },[lang]);
  useEffect(()=>{
    if(entered) return;
    // Deterministic 0 → 100 over ~2.5s: +1 every 25ms, never jumping to 100.
    const t = setInterval(()=>{
      setLoading(prev=>{
        const next = prev + 1;
        if(next>=100){ clearInterval(t); setIntroReady(true); return 100; }
        return next;
      });
    }, 25);
    return ()=>clearInterval(t);
  },[entered]);
  // Lock body scroll while the full-screen loading intro is visible.
  useEffect(()=>{
    if(!introGone){
      const prev = document.body.style.overflow;
      document.body.style.overflow = "hidden";
      return ()=>{ document.body.style.overflow = prev; };
    }
  },[introGone]);
  const enterSite = ()=>{ setEntered(true); setTimeout(()=>setIntroGone(true), 750); };
  const spawnTrail = (x:number,y:number)=>{
    const now = Date.now();
    if(now - lastTrail.current < 55) return;
    lastTrail.current = now;
    const id = ++trailId.current;
    const item:Trail = { id, x, y, size: 8 + Math.random()*8 };
    setTrail(p=>[...p.slice(-18), item]);
    setTimeout(()=> setTrail(p=>p.filter(s=>s.id!==id)), 950);
  };
  const onPointerMove = (e:React.PointerEvent)=>{ if(e.pointerType==="mouse" || e.pointerType==="touch") spawnTrail(e.clientX, e.clientY); };
  useEffect(()=>{
    if(!entered) return;
    const obs = new IntersectionObserver((entries)=>{ entries.forEach(en=>{ if(en.isIntersecting) en.target.classList.add("is-visible"); }); },{ threshold:0.12 });
    const els = document.querySelectorAll(".reveal");
    els.forEach(el=>obs.observe(el));
    return ()=>obs.disconnect();
  },[entered, introGone, category, search, sort, wishlistOnly]);
  useEffect(()=>{
    if(!viewer || !autoRotate) return;
    const t = setInterval(()=> setViewerAngle(a=>(a+2)%360), 40);
    return ()=>clearInterval(t);
  },[viewer, autoRotate]);
  useEffect(()=>{ const t=setInterval(()=>setNowMs(Date.now()),1000); return ()=>clearInterval(t); },[]);
  useEffect(()=>{ if(reviewPaused) return; const t=setInterval(()=>setReviewIdx(i=>(i+1)%REVIEWS.length),4500); return ()=>clearInterval(t); },[reviewPaused]);

  async function reloadRecords(){
    const data = await api("records.list", { collection:"skn-cart" });
    const recs = (data?.records || []) as any[];
    setCart(recs.map(r=>({ recordId:r.id, productId:r.value.productId, size:r.value.size, qty:r.value.qty })));
  }
  async function reloadWishlist(){
    const data = await api("records.list", { collection:"skn-wishlist" });
    const recs = (data?.records || []) as any[];
    setWishlist(recs.map(r=>({ recordId:r.id, productId:r.value.productId })));
  }
  useEffect(()=>{ reloadRecords().catch(()=>{}); reloadWishlist().catch(()=>{}); },[]);
  async function createRow(row:Omit<CartItem,"recordId">){
    const data = await api("records.create", { collection:"skn-cart", value: row, idempotency_key:`skn-cart-${row.productId}-${row.size}-${Date.now()}-${Math.random().toString(36).slice(2,8)}` });
    return data;
  }
  const cartDetailed = useMemo(()=> cart.map(c=>({ ...c, product: PRODUCTS.find(p=>p.id===c.productId)! })).filter(x=>x.product).map(x=>({ ...x, unitPrice: priceFor(x.product, x.size), oldPrice: oldFor(x.product, x.size) })), [cart]);
  const total = cartDetailed.reduce((s,c)=>s + c.unitPrice*c.qty, 0);
  const cartCount = cartDetailed.reduce((s,c)=>s + c.qty, 0);
  const savings = cartDetailed.reduce((s,c)=>s + (c.oldPrice-c.unitPrice)*c.qty, 0);
  const giftProgress = Math.min(100, Math.round((total/1500)*100));
  const remainingGift = Math.max(0, 1500-total);
  const giftUnlocked = total>=1500;
  const heroProduct = PRODUCTS.find(p=>p.id==="black-square-gold") || PRODUCTS[0];

  useEffect(()=>{
    if(giftUnlocked && !prevGift.current){ setConfetti(true); const t=setTimeout(()=>setConfetti(false),3200); return ()=>clearTimeout(t); }
    prevGift.current = giftUnlocked;
  },[giftUnlocked]);

  const filteredProducts = useMemo(()=>{
    let list = [...PRODUCTS];
    if(wishlistOnly){ list = list.filter(p=>wishlist.some(w=>w.productId===p.id)); }
    else if(category==="GLASSES") list = list.filter(p=>p.cat==="MEN");
    else if(category==="NECKLACES") list = list.filter(p=>p.cat==="CHAINS");
    else if(category==="EARRINGS"||category==="BRACELETS"||category==="SETS") list = [];
    const q = search.trim().toLowerCase();
    if(q) list = list.filter(p=> tr(p.name,lang).toLowerCase().includes(q) || tr(p.tagline,lang).toLowerCase().includes(q) || tr(p.desc,lang).toLowerCase().includes(q));
    if(sort==="PRICE_LOW") list.sort((a,b)=>priceFor(a, sizes[a.id]||a.sizes[0]) - priceFor(b, sizes[b.id]||b.sizes[0]));
    if(sort==="PRICE_HIGH") list.sort((a,b)=>priceFor(b, sizes[b.id]||b.sizes[0]) - priceFor(a, sizes[a.id]||a.sizes[0]));
    if(sort==="DISCOUNT") list.sort((a,b)=> (1-priceFor(b, sizes[b.id]||b.sizes[0])/oldFor(b, sizes[b.id]||b.sizes[0])) - (1-priceFor(a, sizes[a.id]||a.sizes[0])/oldFor(a, sizes[a.id]||a.sizes[0])));
    return list;
  },[category, search, sort, wishlistOnly, wishlist, sizes, lang]);

  const giftRemainingText = lang==="DAR" ? `Baqi lik ${remainingGift} DH bach twesli l 1500 DH o takhdi Gift VIP gratuit!` : lang==="FR" ? `Il vous reste ${remainingGift} DH pour atteindre 1500 DH et recevoir le Cadeau VIP gratuit !` : lang==="AR" ? `بقي لكِ ${remainingGift} درهم للوصول إلى 1500 درهم والحصول على هدية VIP مجانية!` : `Only ${remainingGift} DH left to reach 1500 DH and get your free VIP Gift!`;
  const onlyLeft = (stock:number) => lang==="DAR" ? `Baqi ghir ${stock} — 3jli 9bl ma ysali` : lang==="FR" ? `Il ne reste que ${stock} — dépêchez-vous avant rupture` : lang==="AR" ? `لم يتبقَّ سوى ${stock} — سارعي قبل أن ينتهي` : `Only ${stock} left — hurry before it's gone`;
  const stockText = (stock:number) => lang==="DAR" ? `Disponible • Stock : ${stock}` : lang==="FR" ? `Disponible • Stock : ${stock}` : lang==="AR" ? `متوفرة • المخزون : ${stock}` : `Available • Stock: ${stock}`;
  const countdownText = useMemo(()=>{
    const end = new Date(); end.setHours(24,0,0,0);
    const diff = Math.max(0, end.getTime()-nowMs);
    const h = Math.floor(diff/3600000), m = Math.floor(diff%3600000/60000), s = Math.floor(diff%60000/1000);
    return `${String(h).padStart(2,"0")}:${String(m).padStart(2,"0")}:${String(s).padStart(2,"0")}`;
  },[nowMs]);

  const markViewed = (id:string)=> setRecently(prev=> [id, ...prev.filter(x=>x!==id)].slice(0,6));
  const openQuickView = (id:string)=>{ markViewed(id); setQuickView(id); };
  const toggleWishlist = async (p:Product)=>{
    const existing = wishlist.find(w=>w.productId===p.id);
    if(existing){
      setWishlist(prev=>prev.filter(w=>w.productId!==p.id));
      setToast(u("removedWishlist"));
      setTimeout(()=>setToast(""),2200);
      if(existing.recordId){ try{ await api("records.delete",{collection:"skn-wishlist", id:existing.recordId}); }catch{} }
    } else {
      const temp:WishItem = { recordId:null, productId:p.id };
      setWishlist(prev=>[...prev,temp]);
      setToast(u("addedWishlist"));
      setTimeout(()=>setToast(""),2200);
      try{ const created = await api("records.create",{collection:"skn-wishlist", value:{productId:p.id}, idempotency_key:`skn-wish-${p.id}-${Date.now()}-${Math.random().toString(36).slice(2,8)}`}); setWishlist(prev=>prev.map(w=>w.productId===p.id?{...w, recordId: created?.id ?? null}:w)); }catch{}
    }
  };

  const addToCart = async (p:Product)=>{
    const size = sizes[p.id] || p.sizes[0];
    const qty = qtys[p.id] || 1;
    setBusy(true); setCartNote("");
    try{
      const existing = cart.find(c=>c.productId===p.id && c.size===size);
      if(existing){
        const nextQty = Math.min(p.stock, existing.qty+qty);
        if(existing.recordId){ await api("records.replace", { collection:"skn-cart", id: existing.recordId, value:{ productId:p.id, size, qty: nextQty } }); }
        setCart(prev=>prev.map(c=>c===existing?{...c, qty: nextQty}:c));
      } else {
        try{
          const created = await createRow({ productId:p.id, size, qty });
          setCart(prev=>[...prev, { recordId: created?.id ?? null, productId:p.id, size, qty }]);
        } catch(e){
          setCart(prev=>[...prev, { recordId:null, productId:p.id, size, qty }]);
          setCartNote(u("sessionNote"));
        }
      }
      setToast(`${u("addToCartToast")} ${tr(p.name,lang)} ${u("inYourCart")}`);
      setTimeout(()=>setToast(""), 2600);
      setCartOpen(true);
    } catch(e){ setCartNote(e instanceof Error ? e.message : "Erreur f l'ajout."); } finally{ setBusy(false); }
  };
  const updateQty = async (item:CartItem, delta:number)=>{
    const p = PRODUCTS.find(x=>x.id===item.productId); if(!p) return;
    const next = item.qty+delta;
    if(next<=0){ await removeItem(item); return; }
    if(next>p.stock) return;
    setCart(prev=>prev.map(c=>c===item?{...c, qty:next}:c));
    if(item.recordId){ try{ await api("records.replace", { collection:"skn-cart", id:item.recordId, value:{ productId:item.productId, size:item.size, qty:next } }); }catch{} }
  };
  const removeItem = async (item:CartItem)=>{
    setCart(prev=>prev.filter(c=>c!==item));
    if(item.recordId){ try{ await api("records.delete", { collection:"skn-cart", id:item.recordId }); }catch{} }
  };
  const clearCart = async ()=>{
    const items=[...cart]; setCart([]);
    for(const it of items){ if(it.recordId){ try{ await api("records.delete", { collection:"skn-cart", id:it.recordId }); }catch{} } }
  };
  const waForProduct = (p:Product)=>{
    const size = sizes[p.id] || p.sizes[0];
    const finalPrice = priceFor(p, size);
    const finalOld = oldFor(p, size);
    const msg = lang==="DAR" ? `Salam SKN Bghit ncommandi : ${tr(p.name,lang)} — Taille : ${size} — Prix solde : ${finalPrice} DH (au lieu de ${finalOld} DH). Wach baqi disponible ?` : lang==="FR" ? `Bonjour SKN Je veux commander : ${tr(p.name,lang)} — Taille : ${size} — Prix soldé : ${finalPrice} DH (au lieu de ${finalOld} DH). Est-ce encore disponible ?` : lang==="AR" ? `مرحباً SKN أريد أن أطلب: ${tr(p.name,lang)} — المقاس: ${size} — سعر التخفيض: ${finalPrice} درهم (بدل ${finalOld} درهم). هل ما زالت متوفرة؟` : `Hello SKN I want to order: ${tr(p.name,lang)} — Size: ${size} — Sale price: ${finalPrice} DH (instead of ${finalOld} DH). Is it still available?`;
    return `${WHATSAPP_BASE}?text=${encodeURIComponent(msg)}`;
  };
  const waForCart = ()=>{
    const lines = cartDetailed.map(c=>`• ${tr(c.product.name,lang)} (${c.size}) x ${c.qty} = ${c.unitPrice*c.qty} DH`).join("\n");
    const giftLine = giftUnlocked ? `\n${u("giftInCart")}` : "";
    const msg = lang==="DAR" ? `Salam SKN Bghit ncommandi :\n${lines}${giftLine}\n\nTotal : ${total} DH\nWach baqi disponible ? Merci` : lang==="FR" ? `Bonjour SKN Je veux commander :\n${lines}${giftLine}\n\nTotal : ${total} DH\nEst-ce encore disponible ? Merci` : lang==="AR" ? `مرحباً SKN أريد أن أطلب:\n${lines}${giftLine}\n\nالمجموع: ${total} درهم\nهل ما زالت متوفرة؟ شكراً` : `Hello SKN I want to order:\n${lines}${giftLine}\n\nTotal: ${total} DH\nIs it still available? Thank you`;
    return `${WHATSAPP_BASE}?text=${encodeURIComponent(msg)}`;
  };
  const waComingSoon = (label:string)=>{
    const msg = lang==="DAR" ? `Salam SKN Bghit nsifet tsawer dyal ${label} — 3afak 7attohom f site.` : lang==="FR" ? `Bonjour SKN Je veux envoyer des photos pour ${label} — merci de les ajouter au site.` : lang==="AR" ? `مرحباً SKN أريد إرسال صور ${label} — من فضلك أضيفيها إلى الموقع.` : `Hello SKN I want to send photos for ${label} — please add them to the site.`;
    return `${WHATSAPP_BASE}?text=${encodeURIComponent(msg)}`;
  };
  const submitNewsletter = async (e:React.FormEvent)=>{
    e.preventDefault();
    const email = newsletterEmail.trim();
    if(!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)){ setNewsletterState("error"); setNewsletterMsg(u("newsletterError")); return; }
    setNewsletterState("sending"); setNewsletterMsg("");
    try{ await api("records.create",{collection:"skn-newsletter", value:{email, lang, source:"footer"}, idempotency_key:`skn-news-${email}-${Date.now()}`}); setNewsletterState("done"); setNewsletterMsg(u("newsletterThanks")); setNewsletterEmail(""); }
    catch(err){ setNewsletterState("error"); setNewsletterMsg(err instanceof Error? err.message : u("newsletterError")); }
  };
  const visibleFaqs = showAllFaq ? FAQS : FAQS.slice(0,3);
  const viewerProduct = PRODUCTS.find(p=>p.id===viewer) || null;
  const quickProduct = PRODUCTS.find(p=>p.id===quickView) || null;
  const giftIcon = (icon:string) => icon==="pouch" ? <Package className="w-6 h-6" /> : icon==="chain" ? <Sparkles className="w-6 h-6" /> : <Crown className="w-6 h-6" />;
  const cycleLang = ()=>{ const order: Lang[] = ["EN","DAR","FR","AR"]; const idx = order.indexOf(lang); setLang(order[(idx+1)%order.length]); };

  const LangPills = ({ variant, size }: { variant:"light"|"dark"; size?:"md"|"lg" }) => (
    <div className={`flex items-center rounded-full p-1 ${variant==="dark" ? "border border-white/50 bg-black/20" : "border border-[#5B0A1A]/40 bg-white"}`} role="group" aria-label={u("langLabel")}>
      {LANGS.map(l=>{
        const active = lang===l.code;
        const cls = variant==="dark"
          ? (active ? "bg-white text-[#5B0A1A] shadow" : "bg-transparent text-white hover:bg-white/20")
          : (active ? "bg-[var(--burgundy)] text-white shadow" : "bg-white text-[var(--burgundy)] hover:bg-[#F9F3E8]");
        return <button key={l.code} onClick={()=>setLang(l.code)} aria-pressed={active} className={`rounded-full font-bold ${size==="lg" ? "px-4 py-2.5 text-[13px] sm:text-sm" : "px-2 py-1.5 text-[11px] sm:px-2.5 sm:text-[12px]"} ${cls}`}>{l.label}</button>;
      })}
    </div>
  );

  const GiftBlock = ({compact}:{compact?:boolean}) => (
    <div className={compact ? "rounded-2xl border border-[#C9A227]/50 bg-[#FFF8EC] p-4" : "reveal relative overflow-hidden rounded-[26px] border border-[#C9A227]/50 bg-[#FFF8EC] p-5 sm:p-6 card-shadow"}>
      <div className="flex flex-wrap items-start justify-between gap-3">
        <div className="min-w-0"><p className="flex items-center gap-2 font-display font-bold text-[24px] sm:text-[28px] leading-tight text-[#1A1A1A]"><Gift className="w-7 h-7 text-[var(--burgundy)] shrink-0" /><span className="[overflow-wrap:anywhere]">{u("giftTitle")}</span></p><p className="text-[13px] text-[#5A5A5E] mt-1 max-w-[620px] [overflow-wrap:anywhere]">{u("giftSub")}</p></div>
        <span className="shrink-0 rounded-full bg-[var(--burgundy)] px-3 py-1.5 text-[12px] font-bold text-white">{total} / 1500 DH • {giftProgress}%</span>
      </div>
      <div className="mt-4" role="progressbar" aria-valuenow={giftProgress} aria-valuemin={0} aria-valuemax={100} aria-label={u("giftProgressLabel")}>
        <div className="h-[14px] overflow-hidden rounded-full bg-white shadow-inner ring-1 ring-[#C9A227]/40"><div className="h-full rounded-full bg-[#C9A227] transition-all duration-500" style={{width:`${giftProgress}%`}} /></div>
        <div className="mt-2 flex flex-wrap items-center justify-between gap-2 text-[13px] font-bold text-[#1A1A1A]"><span className="[overflow-wrap:anywhere]">{giftUnlocked ? u("giftReached") : giftRemainingText}</span>{giftUnlocked && <span className="text-[#5B0A1A] [overflow-wrap:anywhere]">{u("giftFreeDelivery")}</span>}</div>
      </div>
      <div className="mt-4 grid gap-3 sm:grid-cols-3">
        {GIFT_TIERS.map(t=>{
          const unlocked = total>=t.threshold;
          return <div key={t.threshold} className={`rounded-2xl border p-3.5 ${unlocked ? "border-[#8A6410] bg-white shadow-md" : "border-[#EDEDEF] bg-white/70"}`}><div className="flex items-center justify-between"><span className={`flex h-11 w-11 items-center justify-center rounded-full ${unlocked ? "bg-[#E8D9A8] text-[var(--burgundy)]" : "bg-[#F9F3E8] text-[#5A5A5E]"}`}>{giftIcon(t.icon)}</span><span className={`rounded-full px-2 py-1 text-[10px] font-bold flex items-center gap-1 ${unlocked ? "bg-[#F9F3E8] text-[#5B0A1A]" : "bg-[#EDEDEF] text-[#5A5A5E]"}`}>{unlocked ? <><Check className="h-3 w-3" /> {u("giftMilestone")}</> : <><Lock className="h-3 w-3" /> {u("giftLocked")}</>}</span></div><p className="mt-3 font-bold text-[14px] leading-tight text-[#1A1A1A] [overflow-wrap:anywhere]">{tr(t.name,lang)} • {t.threshold} DH</p><p className="mt-1 text-[12px] leading-relaxed text-[#5A5A5E] [overflow-wrap:anywhere]">{tr(t.desc,lang)}</p></div>;
        })}
      </div>
      {giftUnlocked && !compact && <p className="mt-4 rounded-xl bg-[#3D0710] px-4 py-3 text-center text-sm font-bold text-white [overflow-wrap:anywhere]">{u("giftInCart")}</p>}
    </div>
  );

  const CATS: {code:FilterCat; label:string}[] = [
    { code:"ALL", label: u("filterAll") },
    { code:"GLASSES", label: u("filterGlasses") },
    { code:"NECKLACES", label: u("filterNecklaces") },
    { code:"EARRINGS", label: u("filterEarrings") },
    { code:"BRACELETS", label: u("filterBracelets") },
    { code:"SETS", label: u("filterSets") },
  ];

  return (
    <div data-safe-area-inset-root dir={lang==="AR" ? "rtl" : "ltr"} onPointerMove={onPointerMove} className="min-h-screen w-full overflow-x-clip bg-[var(--cream)] text-[var(--ink)] pb-20 md:pb-0" style={{ boxSizing:"border-box", paddingTop:"var(--safe-area-inset-top)" }}>
      <div className="pointer-events-none fixed inset-0 z-[90]" aria-hidden="true">{trail.map(s=>(<span key={s.id} className="trail-star absolute bg-[#C9A227]" style={{ left:s.x, top:s.y, width:s.size, height:s.size }} />))}</div>
      {confetti && <div className="pointer-events-none fixed inset-0 z-[95] overflow-hidden" aria-hidden="true">{Array.from({length:30}).map((_,i)=>(<span key={i} className="confetti-piece absolute top-[-12px] bg-[#C9A227]" style={{ left:`${(i*23)%100}%`, width:8, height:8, transform:"rotate(45deg)", animationDelay:`${(i%9)*0.18}s`, animationDuration:`${2.2+(i%5)*0.4}s` }} />))}<p className="absolute left-1/2 top-[22%] -translate-x-1/2 rounded-full bg-[#3D0710] px-5 py-3 text-sm font-bold text-white shadow-2xl flex items-center gap-2"><Gift className="h-4 w-4 text-[#E8D9A8]" />{u("giftUnlockedBanner")}</p></div>}
      {!introGone && (
        <div aria-hidden={entered} className={`fixed inset-0 z-[100] overflow-y-auto pt-[max(1rem,var(--safe-area-inset-top))] pb-8 transition-opacity duration-700 ${entered ? "opacity-0 pointer-events-none" : "opacity-100"} bg-[#3D0710]`}>
          <div className="min-h-full flex flex-col items-center justify-center px-5 text-center relative overflow-x-clip">
            {Array.from({length:18}).map((_,i)=>(<span key={i} className="falling absolute bg-[#C9A227]" style={{ left:`${(i*37)%100}%`, top:"-20px", width:7+(i%3)*3, height:7+(i%3)*3, transform:"rotate(45deg)", animationDuration:`${3.5+ (i%5)}s`, animationDelay:`${(i%7)*0.6}s`, opacity:.6 }} />))}
            <div className="relative z-10 mt-4 mb-2 flex w-full max-w-[320px] justify-center"><LangPills variant="dark" /></div>
            <div className="relative mb-1 mt-4"><div className="absolute -inset-3 rounded-full border border-[#C9A227]/30 spin-slow" /><div className="w-[56px] h-[56px] rounded-full bg-[#C9A227]/15 border border-[#C9A227] flex items-center justify-center intro-pulse"><Crown className="w-6 h-6 text-[#E8D9A8]" /></div></div>
            <p className="eyebrow-on-dark mt-5">{u("introTag")}</p>
            <h1 className="font-display text-[clamp(28px,6vw,42px)] leading-[1.05] mt-2"><span className="shine-text font-bold tracking-tight">hiya SKN</span></h1>
            <p className="text-[#FFF8EC] mt-2 max-w-[360px] text-[14px] leading-relaxed font-medium">{u("introDesc")}<br/>{u("introSub")}</p>
            <p className="font-display font-bold text-[#E8D9A8] leading-none mt-5 tabular-nums text-[clamp(36px,8vw,48px)]" aria-live="polite">{loading}%</p>
            <div className="w-full max-w-[280px] mt-4"><div className="flex justify-between text-[11px] tracking-[0.22em] text-[#E8D9A8] font-bold"><span>{u("loading")}</span><span>{loading}%</span></div><div className="h-[5px] rounded-full bg-white/15 overflow-hidden mt-2" role="progressbar" aria-valuenow={loading} aria-valuemin={0} aria-valuemax={100} aria-label={u("loading")}><div className="h-full rounded-full bg-[#C9A227]" style={{ width:`${loading}%`, transition:"width 25ms linear" }} /></div><p className="text-white text-[14px] mt-3 font-medium min-h-[20px]">{loading < 30 ? u("loadingLuxury") : loading < 70 ? u("preparingUniverse") : u("almostReady")}</p></div>
            {introReady ? (<div className="fade-up mt-5 flex flex-col items-center gap-3"><button onClick={enterSite} className="btn-white-on-dark px-6 py-3 rounded-full font-bold text-[15px] tracking-wide flex items-center gap-2">{u("enter")} <Sparkles className="w-4 h-4" /></button><p className="text-white text-[11px] font-medium">{u("introNote")}</p></div>) : (<div className="mt-5 h-[48px]" aria-hidden="true" />)}
          </div>
        </div>
      )}
      <div className="bg-[#3D0710] text-white text-center px-4 py-2.5 text-[11px] sm:text-[12px] font-bold tracking-[0.14em]"><span className="text-[#E8D9A8] flex items-center justify-center gap-2"><Gift className="h-4 w-4 shrink-0" /> {u("announcement")}</span></div>
      <header data-safe-area-sticky-top className="sticky z-40 border-b border-[#C9A227]/25 backdrop-blur-md bg-[#F9F3E8]/95" style={{ top:"var(--safe-area-inset-top)" }}>
        <div className="max-w-7xl mx-auto px-4 sm:px-6 h-[64px] flex items-center justify-between gap-2 sm:gap-3">
          <a href="#top" className="flex items-center gap-2 shrink-0"><span className="w-9 h-9 rounded-full bg-[var(--burgundy)] text-white flex items-center justify-center font-display text-xl font-bold">S</span><span className="font-display text-[24px] sm:text-[26px] leading-none text-[#1A1A1A]"><span className="font-bold text-[var(--burgundy)]">SKN</span></span><span className="hidden md:inline-block text-[10px] tracking-[0.22em] bg-[#FFF8EC] border border-[#8A6410] text-[#5B0A1A] px-2 py-1 rounded-full font-bold">{u("saleWord")} −25%</span></a>
          <nav className="hidden lg:flex items-center gap-6 text-[13px] font-bold text-[#1A1A1A]"><a href="#collection" className="hover:text-[var(--burgundy)]">{u("collectionNav")}</a><a href="#pourquoi" className="hover:text-[var(--burgundy)]">{u("whyNav")}</a><a href="#kifach" className="hover:text-[var(--burgundy)]">{u("howNav")}</a><a href="#avis" className="hover:text-[var(--burgundy)]">{u("reviewsNav")}</a><a href="#faq" className="hover:text-[var(--burgundy)]">{u("faqNav")}</a></nav>
          <div className="flex items-center gap-1.5 sm:gap-2">
            <LangPills variant="light" />
            <button onClick={()=>{ setWishlistOnly(v=>!v); document.getElementById("collection")?.scrollIntoView({behavior:"smooth"}); }} className="relative flex h-10 w-10 items-center justify-center rounded-full border border-[#5B0A1A]/30 bg-white text-[#5B0A1A]" aria-label={u("wishlistLabel")} aria-pressed={wishlistOnly}><Heart className={`h-5 w-5 ${wishlistOnly?"fill-[#5B0A1A]":""}`} />{wishlist.length>0 && <span className="absolute -top-1 -right-1 flex h-[20px] min-w-[20px] items-center justify-center rounded-full bg-[#C9A227] px-1 text-[11px] font-bold text-[#3D0710]">{wishlist.length}</span>}</button>
            <a href={WHATSAPP_BASE} target="_blank" rel="noopener" className="hidden sm:flex items-center gap-1.5 bg-[#25D366] text-white px-3.5 py-2 rounded-full text-[12px] font-bold"><MessageCircle className="w-4 h-4" /> {u("whatsappBtn")}</a>
            <button onClick={()=>setCartOpen(true)} className="relative flex items-center gap-2 bg-[var(--burgundy)] text-white px-3.5 py-2.5 rounded-full text-[13px] font-bold" aria-label="Ouvrir le panier"><ShoppingBag className="w-4 h-4" /><span className="hidden xs:inline sm:inline">{u("cartBtn")}</span>{cartCount>0 && <span className="absolute -top-1.5 -right-1.5 min-w-[22px] h-[22px] px-1 rounded-full bg-[#C9A227] text-[#3D0710] text-[11px] font-bold flex items-center justify-center border-2 border-white">{cartCount}</span>}</button>
            <button onClick={()=>setMenuOpen(v=>!v)} className="lg:hidden w-10 h-10 rounded-full border border-[#5B0A1A] bg-white text-[#5B0A1A] flex items-center justify-center" aria-label={u("menu")}><Menu className="w-5 h-5" /></button>
          </div>
        </div>
        {menuOpen && <div className="lg:hidden px-4 pb-4 flex flex-wrap gap-2 text-[13px] font-bold"><a href="#collection" onClick={()=>setMenuOpen(false)} className="px-3 py-2 rounded-full bg-[#FFF8EC] text-[#5B0A1A] border border-[#8A6410]">{u("collectionNav")}</a><a href="#pourquoi" onClick={()=>setMenuOpen(false)} className="px-3 py-2 rounded-full bg-[#FFF8EC] text-[#5B0A1A] border border-[#8A6410]">{u("whyNav")}</a><a href="#kifach" onClick={()=>setMenuOpen(false)} className="px-3 py-2 rounded-full bg-[#FFF8EC] text-[#5B0A1A] border border-[#8A6410]">{u("howNav")}</a><a href="#avis" onClick={()=>setMenuOpen(false)} className="px-3 py-2 rounded-full bg-[#FFF8EC] text-[#5B0A1A] border border-[#8A6410]">{u("reviewsNav")}</a><a href="#faq" onClick={()=>setMenuOpen(false)} className="px-3 py-2 rounded-full bg-[#FFF8EC] text-[#5B0A1A] border border-[#8A6410]">{u("faqNav")}</a></div>}
      </header>
      <div className="bg-[var(--burgundy)] text-white overflow-hidden py-2.5 border-y border-[#C9A227]/40"><div className="marquee-track flex whitespace-nowrap w-max text-[12px] font-bold tracking-[0.22em]"><span className="pr-8">{u("marquee")}&nbsp;</span><span className="pr-8">{u("marquee")}&nbsp;</span></div></div>
      <main id="top">
        <section className="relative overflow-hidden bg-[#F9F3E8]">
          <div className="orb absolute w-56 h-56 rounded-full bg-[#E8D9A8]/40 left-[-40px] top-[80px]" /><div className="orb absolute w-40 h-40 rounded-full bg-[#5B0A1A]/10 right-[10%] bottom-[40px]" style={{ animationDelay:"1.2s" }} />
          <Sparkle className="twinkle absolute left-[8%] top-[22%] text-[#C9A227] w-6 h-6" /><Sparkle className="twinkle absolute right-[12%] top-[14%] text-[#C9A227] w-5 h-5" style={{ animationDelay:".8s" } as any} /><Sparkle className="twinkle absolute left-[42%] top-[8%] text-[#C9A227] w-4 h-4" style={{ animationDelay:"1.4s" } as any} />
          <div className="max-w-7xl mx-auto px-4 sm:px-6 pt-8 pb-10 sm:pt-12 sm:pb-14 grid lg:grid-cols-[1.05fr_.95fr] gap-8 items-center relative">
            <div className="reveal is-visible">
              <p className="eyebrow flex items-center gap-2"><Sparkles className="w-4 h-4" /> {u("heroEyebrow")}</p>
              <h1 className="font-display text-[clamp(52px,10vw,96px)] leading-[0.88] mt-3 text-[#1A1A1A]"><span className="gold-text font-bold">SKN</span></h1>
              <p className="font-display italic text-[clamp(22px,4vw,32px)] text-[var(--burgundy)] mt-2 leading-tight font-semibold">{u("heroSubtitle")}</p>
              <p className="text-[#5A5A5E] leading-relaxed mt-4 max-w-[520px] [overflow-wrap:anywhere]">{u("heroDesc")}</p>
              <div className="mt-5 inline-flex items-center gap-2 rounded-full bg-[#3D0710] px-4 py-2 text-[13px] font-bold text-white shadow-lg"><Clock className="h-4 w-4 text-[#E8D9A8]" /><span>{u("countdownLabel")}</span><span className="rounded-md bg-white px-2 py-0.5 font-mono text-[13px] text-[#1A1A1A] tabular-nums">{countdownText}</span></div>
              <div className="mt-4 max-w-[460px] rounded-2xl border border-[#C9A227]/50 bg-white p-3"><div className="flex items-center justify-between text-[12px] font-bold text-[#1A1A1A]"><span className="flex items-center gap-1.5"><Gift className="h-4 w-4 text-[var(--burgundy)]" />{u("giftTitle")}</span><span>{total} / 1500 DH • {giftProgress}%</span></div><div className="mt-2 h-[10px] overflow-hidden rounded-full bg-[#F9F3E8]"><div className="h-full rounded-full bg-[#C9A227] transition-all" style={{width:`${giftProgress}%`}} /></div><p className="mt-1.5 text-[12px] font-medium text-[#5A5A5E]">{giftUnlocked ? u("giftReached") : giftRemainingText}</p></div>
              <div className="flex flex-wrap gap-3 mt-5"><a href="#collection" className="btn-gold px-6 py-3.5 rounded-full font-bold text-sm flex items-center gap-2">{u("shopCollection")} <ArrowDown className="w-4 h-4" /></a><a href="https://wa.me/212605770105" target="_blank" rel="noopener" className="btn-burgundy px-6 py-3.5 rounded-full font-bold text-sm flex items-center gap-2"><MessageCircle className="w-4 h-4" /> {u("orderWA")}</a></div>
              <div className="flex flex-wrap gap-2 mt-5 text-[12px] font-bold text-[#1A1A1A]"><span className="px-3 py-1.5 rounded-full bg-white border border-[#8A6410]">{u("upTo")}</span><span className="px-3 py-1.5 rounded-full bg-white border border-[#8A6410]">{u("stockLimited")}</span><span className="px-3 py-1.5 rounded-full bg-white border border-[#8A6410]">{u("luxuryBox")}</span></div>
              <div className="flex items-center gap-3 mt-6"><div className="flex -space-x-2">{[img14,img8,img1].map((s,i)=><img key={i} src={s} alt="SKN sunglasses" className="w-10 h-10 rounded-full object-cover border-2 border-white shadow" />)}</div><div><Stars /><p className="text-xs font-bold text-[#5A5A5E]">{u("loved")}</p></div></div>
            </div>
            <div className="relative reveal is-visible">
              <div className="absolute left-1/2 top-1/2 -z-0 h-[112%] w-[112%] -translate-x-1/2 -translate-y-1/2 rounded-full border border-[#C9A227]/50 spin-slow" />
              <div className="absolute left-1/2 top-1/2 h-[96%] w-[96%] -translate-x-1/2 -translate-y-1/2 rounded-full border border-dashed border-[#8A6410]/30" />
              <div className="relative rounded-[28px] overflow-hidden card-shadow bg-white p-2 rotate-[-1deg]"><img src={img14} alt="SKN Black Square Gold" className="w-full aspect-[4/3.4] object-cover rounded-[22px] bg-[#FFF8EC]" /><div className="absolute top-5 left-5 bg-[var(--burgundy)] text-white px-3 py-1.5 rounded-full text-[11px] font-bold tracking-widest shadow">{u("bestSeller")}</div><div className="absolute bottom-5 left-5 right-5 bg-white/95 backdrop-blur rounded-2xl p-3.5 flex items-center justify-between gap-3"><div><p className="font-display font-bold text-[19px] leading-none text-[#1A1A1A]">{tr(heroProduct.name,lang)}</p><p className="text-xs mt-1"><span className="font-bold text-[var(--burgundy)] text-base">289 DH</span> <span className="line-through text-[#8A8A8E]">389 DH</span> <span className="text-[#5B0A1A] font-bold">• {u("available")}</span></p></div><button onClick={()=>openQuickView(heroProduct.id)} className="shrink-0 bg-[var(--burgundy)] text-white px-4 py-2.5 rounded-full text-xs font-bold">{u("seeIt")}</button></div></div>
              <div className="floaty absolute -top-3 right-2 sm:right-[-6px] z-10 rounded-2xl border border-[#C9A227]/50 bg-white px-3 py-2 shadow-lg flex items-center gap-2 text-xs font-bold text-[#1A1A1A]"><Gift className="h-4 w-4 text-[var(--burgundy)]" /><span>{u("freeGiftMini")}<span className="block text-[10px] font-medium text-[#5A5A5E]">{u("giftMiniSub")}</span></span></div>
              <div className="floaty2 absolute -left-1 top-[38%] z-10 hidden sm:flex items-center gap-2 rounded-2xl bg-[#3D0710] px-3 py-2 text-xs font-bold text-white shadow-lg"><span className="text-[#E8D9A8]">{u("upTo")}</span></div>
              <div className="floaty absolute -bottom-4 right-4 z-10 flex items-center gap-2 rounded-2xl bg-white px-3 py-2 text-xs font-bold text-[#1A1A1A] shadow-lg border border-[#C9A227]/40"><Star className="h-4 w-4 fill-[#C9A227] text-[#C9A227]" /><span>{u("ratingMini")}</span></div>
              <div className="floaty2 absolute -bottom-4 left-4 z-10 rounded-2xl bg-[#3D0710] px-3 py-2 text-xs font-bold text-white shadow-lg">{onlyLeft(7)}</div>
            </div>
          </div>
          <div className="max-w-7xl mx-auto px-4 sm:px-6 pb-8"><div className="grid grid-cols-2 lg:grid-cols-4 gap-3 rounded-[24px] border border-[#C9A227]/40 bg-white p-4 sm:p-5">
            {[{icon:<Heart className="h-5 w-5" />, t:u("statsClients"), s:u("statsClientsSub")},{icon:<Star className="h-5 w-5" />, t:u("statsRating"), s:u("statsRatingSub")},{icon:<Truck className="h-5 w-5" />, t:u("statsDelivery"), s:u("statsDeliverySub")},{icon:<ShieldCheck className="h-5 w-5" />, t:u("statsPayment"), s:u("statsPaymentSub")}].map((st,i)=>(<div key={i} className="flex items-start gap-3 rounded-2xl p-2"><span className="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-[#F9F3E8] text-[var(--burgundy)]">{st.icon}</span><span><span className="block text-[15px] font-bold leading-tight text-[#1A1A1A] [overflow-wrap:anywhere]">{st.t}</span><span className="block text-[12px] leading-snug text-[#5A5A5E] [overflow-wrap:anywhere]">{st.s}</span></span></div>))}
          </div></div>
        </section>

        <section className="max-w-7xl mx-auto px-4 sm:px-6 pt-10 sm:pt-12"><GiftBlock /></section>

        <section id="collection" className="max-w-7xl mx-auto px-4 sm:px-6 py-12 sm:py-16">
          <div className="flex flex-col sm:flex-row sm:items-end justify-between gap-4 reveal"><div><p className="eyebrow">{u("collectionEyebrow")}</p><h2 className="font-display text-[clamp(34px,6vw,54px)] leading-[0.95] mt-2 text-[#1A1A1A]">{u("collectionTitleA")} <span className="gold-text italic">{u("collectionTitleB")}</span></h2><p className="text-[#5A5A5E] mt-2 max-w-[560px] [overflow-wrap:anywhere]">{u("collectionSub")}</p></div><p className="text-sm font-bold bg-[#FFF8EC] border border-[#8A6410] text-[#5B0A1A] rounded-full px-4 py-2 shrink-0">{u("piecesLabel")}</p></div>
          {toast && <div className="mt-6 bg-[#3D0710] text-white px-4 py-3 rounded-2xl flex items-center gap-2 text-sm font-bold"><Check className="w-5 h-5 text-[#E8D9A8]" /><span className="[overflow-wrap:anywhere]">{toast}</span></div>}
          {cartNote && <div className="mt-3 bg-[#FFF8EC] border border-[#8A6410] text-[#1A1A1A] px-4 py-3 rounded-2xl text-sm font-medium [overflow-wrap:anywhere]">{cartNote}</div>}

          <div className="sticky z-30 mt-7 rounded-[24px] border border-[#C9A227]/40 bg-white p-3 shadow-lg" style={{ top:"calc(var(--safe-area-inset-top) + 64px)" }}>
            <div className="flex flex-col gap-3 lg:flex-row lg:items-center">
              <label className="flex flex-1 items-center gap-2 rounded-full border border-[#EDEDEF] bg-[#F9F3E8] px-4 py-2.5"><Search className="h-4 w-4 shrink-0 text-[#8A6410]" /><span className="sr-only">{u("searchPlaceholder")}</span><input value={search} onChange={e=>setSearch(e.target.value)} placeholder={u("searchPlaceholder")} className="w-full bg-transparent text-sm font-medium text-[#1A1A1A] outline-none placeholder:text-[#8A8A8E]" /></label>
              <label className="flex items-center gap-2 text-[13px] font-bold text-[#1A1A1A]"><span className="shrink-0">{u("sortLabel")}</span><select value={sort} onChange={e=>setSort(e.target.value as SortMode)} className="rounded-full border border-[#EDEDEF] bg-white px-3 py-2.5 text-[13px] font-bold text-[#1A1A1A] outline-none"><option value="FEATURED">{u("sortFeatured")}</option><option value="PRICE_LOW">{u("sortPriceLow")}</option><option value="PRICE_HIGH">{u("sortPriceHigh")}</option><option value="DISCOUNT">{u("sortDiscount")}</option></select></label>
            </div>
            <div className="mt-3 flex gap-2 overflow-x-auto no-scrollbar pb-1" role="group" aria-label={u("filterLabel")}>
              {CATS.map(c=>{ const active = !wishlistOnly && category===c.code; return <button key={c.code} onClick={()=>{ setWishlistOnly(false); setCategory(c.code); }} aria-pressed={active} className={`shrink-0 rounded-full px-4 py-2.5 text-[13px] font-bold border-2 transition-all ${active ? "bg-[var(--burgundy)] text-white border-[var(--burgundy)] shadow" : "bg-white text-[#1A1A1A] border-[#EDEDEF] hover:border-[#8A6410]"}`}>{c.label}</button>; })}
              <button onClick={()=>{ setWishlistOnly(true); }} aria-pressed={wishlistOnly} className={`shrink-0 rounded-full px-4 py-2.5 text-[13px] font-bold border-2 flex items-center gap-1.5 ${wishlistOnly ? "bg-[#3D0710] text-white border-[#3D0710]" : "bg-white text-[#1A1A1A] border-[#EDEDEF]"}`}><Heart className="h-4 w-4" /> {u("wishlistOnly")} ({wishlist.length})</button>
              {(search || wishlistOnly || category!=="ALL") && <button onClick={()=>{ setSearch(""); setCategory("ALL"); setWishlistOnly(false); setSort("FEATURED"); }} className="shrink-0 rounded-full px-4 py-2.5 text-[13px] font-bold text-[var(--burgundy)] underline">{u("clearFilters")}</button>}
            </div>
            <p className="mt-1 text-[12px] font-bold text-[#5A5A5E]">{u("showingCount")} {filteredProducts.length} / {PRODUCTS.length}</p>
          </div>

          {recently.length>0 && <div className="mt-6"><p className="text-[12px] font-bold tracking-widest text-[#5A5A5E]">{u("recentlyViewed")}</p><div className="mt-2 flex gap-3 overflow-x-auto no-scrollbar pb-1">{recently.map(id=>{ const p=PRODUCTS.find(x=>x.id===id); if(!p) return null; return <button key={id} onClick={()=>openQuickView(id)} className="flex shrink-0 items-center gap-2 rounded-full border border-[#C9A227]/50 bg-white p-1.5 pr-4 shadow-sm"><img src={p.img} alt={tr(p.name,lang)} className="h-10 w-10 rounded-full object-cover bg-[#FFF8EC]" /><span className="text-left text-[12px] font-bold leading-tight text-[#1A1A1A] [overflow-wrap:anywhere]">{tr(p.name,lang)}<span className="block font-bold text-[var(--burgundy)]">{priceFor(p, sizes[p.id]||p.sizes[0])} DH</span></span></button>; })}</div></div>}

          {(category==="EARRINGS"||category==="BRACELETS"||category==="SETS") && !wishlistOnly && (
            <div className="mt-6 rounded-[24px] border-2 border-dashed border-[#8A6410] bg-[#FFF8EC] p-5 text-center"><p className="font-display text-[26px] font-bold text-[#1A1A1A]">{u("comingSoon")}</p><p className="mt-1 text-sm text-[#5A5A5E]">{u("comingCat")}</p><a href={waComingSoon(u("filterAll"))} target="_blank" rel="noopener" className="mt-4 inline-flex items-center gap-2 rounded-full bg-[#25D366] px-5 py-3 text-sm font-bold text-white"><MessageCircle className="h-4 w-4" /> {u("sendPhotos")}</a></div>
          )}
          {wishlistOnly && filteredProducts.length===0 && <div className="mt-6 rounded-[24px] border border-[#C9A227]/40 bg-white p-6 text-center"><Heart className="mx-auto h-10 w-10 text-[#C9A227]" /><p className="mt-3 text-sm font-bold text-[#1A1A1A] [overflow-wrap:anywhere]">{u("wishlistEmpty")}</p></div>}
          {!wishlistOnly && filteredProducts.length===0 && !(category==="EARRINGS"||category==="BRACELETS"||category==="SETS") && <div className="mt-6 rounded-[24px] border border-[#C9A227]/40 bg-white p-6 text-center"><Search className="mx-auto h-8 w-8 text-[#8A6410]" /><p className="mt-3 font-bold text-[#1A1A1A]">{u("noResults")}</p><p className="text-sm text-[#5A5A5E]">{u("noResultsHint")}</p></div>}

          <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5 mt-6">
            {filteredProducts.map((p)=>{
              const size = sizes[p.id] || p.sizes[0];
              const finalPrice = priceFor(p, size);
              const finalOld = oldFor(p, size);
              const pct = Math.round((1 - finalPrice/finalOld)*100);
              const qty = qtys[p.id] || 1;
              const low = p.stock <= 6;
              const angle = spinAngles[p.id] || 0;
              const bioIsOpen = !!bioOpen[p.id];
              const badgeLabel = p.badge==="SOLDE" ? u("saleWord") : p.badge;
              const isMen = p.cat==="MEN";
              const wished = wishlist.some(w=>w.productId===p.id);
              return (
                <article key={p.id} className="reveal group overflow-hidden rounded-[24px] border border-[#EDEDEF] bg-white hover:-translate-y-1.5 transition-transform duration-300 card-shadow">
                  <div className="relative overflow-hidden touch-none select-none bg-[#FFF8EC]" style={{perspective:"900px"}}
                    onPointerDown={(e)=>{ cardDrag.current={id:p.id,startX:e.clientX,startAngle:angle}; (e.target as HTMLElement).setPointerCapture?.(e.pointerId); }}
                    onPointerMove={(e)=>{ if(cardDrag.current?.id===p.id){ const dx=e.clientX-cardDrag.current.startX; setSpinAngles(prev=>({...prev,[p.id]:cardDrag.current!.startAngle+dx*0.45})); } }}
                    onPointerUp={()=>{cardDrag.current=null;}} onPointerCancel={()=>{cardDrag.current=null;}}>
                    <div style={{ transform:`rotateY(${angle}deg)`, transformStyle:"preserve-3d", transition: cardDrag.current?.id===p.id ? "none" : "transform .25s ease" }} className="relative">
                      <img src={p.img} alt={tr(p.name,lang)} className="w-full aspect-[4/3.2] object-cover group-hover:scale-[1.06] transition-transform duration-500 bg-[#FFF8EC]" draggable={false} />
                    </div>
                    <div className="absolute top-3 left-3 flex flex-wrap gap-2"><span className="px-2.5 py-1 text-[10px] font-bold tracking-widest shadow rounded-full bg-[#5B0A1A] text-white">{isMen ? u("catMen") : u("catChains")}</span><span className="px-2.5 py-1 text-[10px] font-bold tracking-widest shadow rounded-full bg-[#5B0A1A] text-white">{u("saleWord")} −{pct}%</span><span className="px-2.5 py-1 text-[10px] font-bold tracking-widest shadow rounded-full bg-[#C9A227] text-[#3D0710]">{badgeLabel}</span></div>
                    <button onClick={()=>toggleWishlist(p)} aria-label={`${u("wishlistLabel")} ${tr(p.name,lang)}`} aria-pressed={wished} className={`absolute top-3 right-3 z-10 flex h-10 w-10 items-center justify-center rounded-full shadow-lg bg-white ${wished ? "text-[#5B0A1A]" : "text-[#5B0A1A]"}`}><Heart className={`h-5 w-5 ${wished?"fill-[#5B0A1A]":""}`} /></button>
                    <div className="absolute bottom-3 left-3 right-3 z-10 flex gap-2"><button onClick={()=>openQuickView(p.id)} className="flex flex-1 items-center justify-center gap-1.5 rounded-full bg-white px-3 py-2.5 text-[12px] font-bold text-[#1A1A1A] shadow"><Eye className="h-4 w-4" /> {u("quickView")}</button><button onClick={()=>{ setViewer(p.id); setViewerAngle(angle||0); setAutoRotate(true); markViewed(p.id); }} className="flex items-center gap-1.5 rounded-full bg-[#1A1A1A] px-3 py-2.5 text-[12px] font-bold text-white shadow"><RotateCw className="h-4 w-4" /> {u("view360")}</button></div>
                  </div>
                  <p className="flex items-center gap-1.5 px-4 pt-3 text-[11px] font-medium text-[#8A8A8E]"><Hand className="h-3.5 w-3.5 text-[#8A6410]" /><span className="[overflow-wrap:anywhere]">{u("spinHint")}</span></p>
                  <div className="p-4 sm:p-5 pt-2">
                    <div className="flex items-start justify-between gap-3"><div><h3 className="font-display font-semibold text-[24px] leading-[1.05] text-[#1A1A1A] [overflow-wrap:anywhere]">{tr(p.name,lang)}</h3><p className="text-[13px] text-[#8A8A8E] italic mt-1 [overflow-wrap:anywhere]">{tr(p.tagline,lang)}</p></div><div className="text-right shrink-0"><p className="font-bold text-[20px] text-[var(--burgundy)]">{finalPrice} DH</p><p className="text-[13px] line-through text-[#8A8A8E]">{finalOld} DH</p></div></div>
                    <p className="text-[13px] leading-relaxed text-[#5A5A5E] mt-2 [overflow-wrap:anywhere]">{tr(p.desc,lang)}</p>
                    <div className="mt-3 rounded-2xl border border-[#EDEDEF] bg-[#F9F3E8]"><button onClick={()=>setBioOpen(prev=>({...prev,[p.id]:!prev[p.id]}))} aria-expanded={bioIsOpen} className="flex w-full items-center justify-between gap-2 px-3.5 py-3 text-left text-[13px] font-bold text-[var(--burgundy)]"><span>{bioIsOpen ? u("bioHide") : u("bioBtn")}</span><ChevronDown className={`h-4 w-4 shrink-0 transition-transform ${bioIsOpen?"rotate-180":""}`} /></button>{bioIsOpen && <p className="px-3.5 pb-3.5 text-[13px] leading-relaxed text-[#5A5A5E] [overflow-wrap:anywhere]">{tr(p.bio,lang)}</p>}</div>
                    <div className="flex items-center gap-1.5 mt-3 text-[12px] font-bold"><span className={`w-2.5 h-2.5 rounded-full ${low ? "bg-[#C9A227]" : "bg-[#5B0A1A]"}`} />{low ? <span className="text-[#5B0A1A] [overflow-wrap:anywhere]">{onlyLeft(p.stock)}</span> : <span className="text-[#1A1A1A]">{stockText(p.stock)}</span>}</div>
                    <div className="mt-4"><p className="text-[11px] font-bold tracking-widest text-[#5A5A5E]">{u("sizeLabel")}</p><div className="flex flex-wrap gap-2 mt-2">{p.sizes.map((s, idx)=>{ const extra = idx*20; return (<button key={s} onClick={()=>setSizes(prev=>({...prev,[p.id]:s}))} aria-pressed={size===s} className={`px-3.5 py-2 text-[12px] font-bold border rounded-full ${size===s ? "bg-[var(--burgundy)] text-white border-[var(--burgundy)]" : "bg-white border-[#EDEDEF] text-[#1A1A1A] hover:border-[#8A6410]"}`}>{extra===0 ? s : `${s} +${extra} DH`}</button>); })}</div><p className="mt-2 text-[12px] font-medium text-[#5A5A5E] [overflow-wrap:anywhere]">{u("priceChangesWithSize")}</p></div>
                    <div className="flex items-center justify-between gap-3 mt-4"><div className="flex items-center gap-1 bg-[#F9F3E8] rounded-full p-1"><button onClick={()=>setQtys(prev=>({...prev,[p.id]:Math.max(1,(prev[p.id]||1)-1)}))} className="w-8 h-8 rounded-full bg-white flex items-center justify-center text-[#1A1A1A]" aria-label={u("decQty")}><Minus className="w-4 h-4" /></button><span className="w-7 text-center font-bold text-sm text-[#1A1A1A]">{qty}</span><button onClick={()=>setQtys(prev=>({...prev,[p.id]:Math.min(p.stock,(prev[p.id]||1)+1)}))} className="w-8 h-8 rounded-full bg-white flex items-center justify-center text-[#1A1A1A]" aria-label={u("incQty")}><Plus className="w-4 h-4" /></button></div><p className="text-[12px] font-bold text-[#5A5A5E]">{u("totalLabel")} <span className="text-[var(--burgundy)] text-[15px] font-bold">{finalPrice*qty} DH</span></p></div>
                    <div className="grid grid-cols-2 gap-2 mt-4"><button disabled={busy} onClick={()=>addToCart(p)} className="btn-gold py-3.5 rounded-full font-bold text-[13px] flex items-center justify-center gap-1.5 disabled:opacity-60"><ShoppingBag className="w-4 h-4" /> {u("addBtn")}</button><a href={waForProduct(p)} target="_blank" rel="noopener" className="bg-[#25D366] text-white py-3.5 rounded-full font-bold text-[13px] flex items-center justify-center gap-1.5"><MessageCircle className="w-4 h-4" /> {u("whatsappBtn")}</a></div>
                  </div>
                </article>
              );
            })}
          </div>
          <p className="text-center text-xs text-[#5A5A5E] mt-5">{u("priceNote")}</p>
        </section>

        <section className="max-w-7xl mx-auto px-4 sm:px-6 pb-12"><div className="reveal text-center"><p className="eyebrow">{u("instaTitle")}</p><h2 className="font-display text-[clamp(28px,5vw,42px)] font-bold text-[#1A1A1A] mt-1">{u("instaTitle")}</h2><p className="text-sm text-[#5A5A5E] mt-1">{u("instaSub")}</p></div><div className="mt-5 grid grid-cols-2 sm:grid-cols-4 gap-3">{[img1,img5,img8,img11].map((s,i)=>(<a key={i} href="https://www.instagram.com/skn" target="_blank" rel="noopener" className="group relative overflow-hidden rounded-[24px] shadow bg-[#FFF8EC]"><img src={s} alt="hiya SKN Instagram gallery" className="aspect-square w-full object-cover transition-transform duration-500 group-hover:scale-110" /><span className="absolute inset-0 flex items-center justify-center bg-black/0 text-white opacity-0 transition group-hover:bg-black/35 group-hover:opacity-100"><Instagram className="h-8 w-8" /></span></a>))}</div></section>

        <section id="pourquoi" className="bg-[#3D0710] text-white relative overflow-hidden"><div className="max-w-7xl mx-auto px-4 sm:px-6 py-12 sm:py-16 relative"><div className="reveal"><p className="eyebrow-on-dark">{u("whyEyebrow")}</p><h2 className="font-display text-[clamp(32px,6vw,52px)] leading-[0.95] mt-2 text-white">{u("whyTitleA")} <span className="gold-text-on-dark italic">{u("whyTitleB")}</span></h2></div><div className="grid sm:grid-cols-3 gap-4 mt-8">{FEATURES.map((f,i)=>{ const Icon = f.icon==="gem" ? Gem : f.icon==="truck" ? Truck : BadgeCheck; return (<div key={i} className="reveal rounded-[24px] border border-[#C9A227]/30 bg-white/5 p-5"><div className="w-12 h-12 rounded-full bg-[#C9A227]/20 text-[#E8D9A8] flex items-center justify-center"><Icon className="w-7 h-7" /></div><h3 className="font-display font-bold text-[24px] mt-4 text-white">{tr(f.title,lang)}</h3><p className="text-sm leading-relaxed text-white mt-1.5 [overflow-wrap:anywhere]">{tr(f.desc,lang)}</p></div>); })}</div><div className="mt-8 rounded-[24px] bg-[#5B0A1A] border border-[#C9A227]/40 p-5 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 reveal"><div><p className="font-display font-bold text-[26px] text-white">{u("setRoyalTitle")}</p><p className="text-sm text-white">{u("setRoyalSub")}</p></div><a href="#collection" className="btn-white-on-dark px-5 py-3 rounded-full font-bold text-sm shrink-0">{u("setRoyalBtn")}</a></div></div></section>
        <section id="kifach" className="max-w-7xl mx-auto px-4 sm:px-6 py-12 sm:py-16 bg-white"><div className="reveal"><p className="eyebrow">{u("howEyebrow")}</p><h2 className="font-display text-[clamp(32px,6vw,52px)] leading-[0.95] mt-2 text-[#1A1A1A]">{u("howTitleA")} <span className="gold-text italic">{u("howTitleB")}</span></h2></div><div className="grid sm:grid-cols-3 gap-4 mt-8">{STEPS.map((s,i)=>(<div key={i} className="reveal relative rounded-[24px] bg-[#F9F3E8] card-shadow border border-[#EDEDEF] p-5 overflow-hidden"><span className="font-display text-[64px] leading-none text-[#C9A227]/30 font-bold absolute top-3 right-4">{s.n}</span><div className="w-11 h-11 rounded-full bg-[var(--burgundy)] text-white flex items-center justify-center font-display font-bold text-lg">{s.n}</div><h3 className="font-display font-bold text-[24px] mt-4 text-[#1A1A1A]">{tr(s.title,lang)}</h3><p className="text-sm leading-relaxed text-[#5A5A5E] mt-1.5 [overflow-wrap:anywhere]">{tr(s.desc,lang)}</p></div>))}</div><div className="mt-6 flex flex-wrap gap-3 justify-center reveal"><a href={WHATSAPP_BASE} target="_blank" rel="noopener" className="bg-[#25D366] text-white px-6 py-3.5 rounded-full font-bold text-sm flex items-center gap-2"><MessageCircle className="w-4 h-4" /> {u("startOrder")}</a><a href="#collection" className="btn-secondary-gold px-6 py-3.5 rounded-full font-bold text-sm flex items-center gap-2">{u("shopCollection")} <ArrowRight className="w-4 h-4" /></a></div></section>
        <section id="avis" className="bg-[#F9F3E8] border-y border-[#C9A227]/30"><div className="max-w-4xl mx-auto px-4 sm:px-6 py-12 sm:py-16"><div className="reveal flex items-end justify-between gap-4"><div><p className="eyebrow">{u("reviewsEyebrow")}</p><h2 className="font-display text-[clamp(32px,6vw,52px)] leading-[0.95] mt-2 text-[#1A1A1A]">{u("reviewsTitleA")} <span className="gold-text italic">{u("reviewsTitleB")}</span></h2></div><span className="hidden sm:block"><Stars /></span></div>
        <div className="mt-8 reveal rounded-[24px] bg-white p-6 sm:p-8 card-shadow border border-[#EDEDEF]" onMouseEnter={()=>setReviewPaused(true)} onMouseLeave={()=>setReviewPaused(false)}>
          <div className="flex items-center justify-between gap-3"><button onClick={()=>setReviewIdx((reviewIdx-1+REVIEWS.length)%REVIEWS.length)} aria-label={u("prevReview")} className="flex h-10 w-10 shrink-0 items-center justify-center rounded-full border border-[#8A6410] bg-[#F9F3E8] text-[#5B0A1A]"><ChevronLeft className="h-5 w-5" /></button><div className="text-center"><div className="flex justify-center"><Stars /></div><blockquote className="mt-3 text-[16px] leading-relaxed text-[#1A1A1A] [overflow-wrap:anywhere]">“{tr(REVIEWS[reviewIdx].text,lang)}”</blockquote><p className="mt-4 flex items-center justify-center gap-2 font-bold text-sm text-[#1A1A1A]"><span className="flex h-9 w-9 items-center justify-center rounded-full bg-[var(--burgundy)] text-white">{REVIEWS[reviewIdx].n[0]}</span>{REVIEWS[reviewIdx].n}</p></div><button onClick={()=>setReviewIdx((reviewIdx+1)%REVIEWS.length)} aria-label={u("nextReview")} className="flex h-10 w-10 shrink-0 items-center justify-center rounded-full border border-[#8A6410] bg-[#F9F3E8] text-[#5B0A1A]"><ChevronRight className="h-5 w-5" /></button></div>
          <div className="mt-5 flex justify-center gap-2">{REVIEWS.map((_,i)=>(<button key={i} onClick={()=>setReviewIdx(i)} aria-label={`Review ${i+1}`} className={`h-2.5 rounded-full transition-all ${i===reviewIdx ? "w-8 bg-[var(--burgundy)]" : "w-2.5 bg-[#C9A227]/50"}`} />))}</div>
        </div>
        <div className="mt-4 grid sm:grid-cols-3 gap-4">{REVIEWS.map((a,i)=>(<button key={i} onClick={()=>setReviewIdx(i)} className={`rounded-[24px] border p-4 text-left transition ${i===reviewIdx ? "border-[#8A6410] bg-white shadow" : "border-[#EDEDEF] bg-white/70"}`}><span className="flex"><Stars /></span><span className="mt-2 block text-[13px] leading-relaxed text-[#1A1A1A] [overflow-wrap:anywhere]">“{tr(a.text,lang)}”</span><span className="mt-3 flex items-center gap-2 text-[13px] font-bold text-[#1A1A1A]"><span className="flex h-7 w-7 items-center justify-center rounded-full bg-[var(--burgundy)] text-white">{a.n[0]}</span>{a.n}</span></button>))}</div>
        </div></section>
        <section id="faq" className="max-w-3xl mx-auto px-4 sm:px-6 py-12 sm:py-16 bg-white"><div className="text-center reveal"><p className="eyebrow">{u("faqEyebrow")}</p><h2 className="font-display text-[clamp(32px,6vw,50px)] leading-[0.95] mt-2 text-[#1A1A1A]">{u("faqTitleA")} <span className="gold-text italic">{u("faqTitleB")}</span></h2><p className="text-[#5A5A5E] text-sm mt-2">{u("faqSub")}</p></div><div className="mt-7 space-y-3">{visibleFaqs.map((f,i)=>{ const open = faqOpen===i; return (<div key={i} className="reveal bg-[#F9F3E8] rounded-2xl border border-[#EDEDEF] overflow-hidden"><button onClick={()=>setFaqOpen(open?null:i)} aria-expanded={open} className="w-full flex items-center justify-between gap-3 px-5 py-4 text-left font-bold text-[15px] text-[#1A1A1A]"><span className="[overflow-wrap:anywhere]">{tr(f.q,lang)}</span><ChevronDown className={`w-5 h-5 shrink-0 transition-transform duration-300 text-[#5B0A1A] ${open?"rotate-180":""}`} /></button><div className={`grid transition-all duration-300 ${open ? "grid-rows-[1fr] opacity-100" : "grid-rows-[0fr] opacity-0"}`}><p className="overflow-hidden px-5 text-sm leading-relaxed text-[#5A5A5E] [overflow-wrap:anywhere]"><span className="block pb-5">{tr(f.a,lang)}</span></p></div></div>); })}</div>{!showAllFaq && <div className="text-center mt-4"><button onClick={()=>setShowAllFaq(true)} className="font-bold text-sm underline underline-offset-4 decoration-[#8A6410] text-[var(--burgundy)]">{u("showMore")}</button></div>}{showAllFaq && <div className="text-center mt-4"><button onClick={()=>setShowAllFaq(false)} className="font-bold text-sm underline underline-offset-4 decoration-[#8A6410] text-[var(--burgundy)]">{u("showLess")}</button></div>}</section>
        <section className="max-w-7xl mx-auto px-4 sm:px-6 pb-14 bg-[#F9F3E8]"><div className="reveal relative overflow-hidden rounded-[28px] bg-[var(--burgundy)] text-white p-6 sm:p-10 text-center"><Sparkle className="twinkle absolute left-[12%] top-[18%] text-[#E8D9A8] w-6 h-6" /><Sparkle className="twinkle absolute right-[14%] bottom-[18%] text-[#E8D9A8] w-7 h-7" style={{ animationDelay:"1s" } as any} /><p className="eyebrow-on-dark">{u("ctaEyebrow")}</p><h2 className="font-display text-[clamp(34px,7vw,58px)] leading-[0.95] mt-2 text-white">{u("ctaTitleA")} <span className="gold-text-on-dark italic">{u("ctaTitleB")}</span> {u("ctaTitleC")}</h2><p className="text-white max-w-[520px] mx-auto mt-3 text-sm leading-relaxed font-medium">{u("ctaDesc")}</p><div className="flex flex-wrap justify-center gap-3 mt-6"><a href={WHATSAPP_BASE} target="_blank" rel="noopener" className="bg-[#25D366] text-white px-6 py-3.5 rounded-full font-bold text-sm flex items-center gap-2 shadow-lg border border-white/30"><MessageCircle className="w-4 h-4" /> {u("whatsappBtn")} {WA_DISPLAY}</a><a href="#collection" className="btn-white-on-dark px-6 py-3.5 rounded-full font-bold text-sm">{u("shopCollection")}</a></div></div></section>
      </main>
      <footer className="bg-[#1A1A1A] text-white"><div className="max-w-7xl mx-auto px-4 sm:px-6 py-10 grid gap-10 sm:grid-cols-2 lg:grid-cols-4"><div><p className="font-display text-[32px] text-white"><span className="gold-text-on-dark font-bold">SKN</span></p><p className="text-sm leading-relaxed mt-2 text-white [overflow-wrap:anywhere]">{u("footerDesc")}</p><p className="mt-4 text-xs font-bold tracking-widest text-[#E8D9A8]">{u("paymentsTitle")}</p><p className="mt-2 flex flex-wrap gap-2 text-[12px] font-bold"><span className="rounded-full bg-white px-3 py-1.5 text-[#1A1A1A]">COD</span><span className="rounded-full bg-white px-3 py-1.5 text-[#1A1A1A]">CMI</span><span className="rounded-full bg-white px-3 py-1.5 text-[#1A1A1A]">{u("statsPayment")}</span></p></div><div><p className="font-bold text-white text-sm tracking-widest">{u("contactTitle")}</p><div className="mt-3 space-y-2 text-sm"><a href={WHATSAPP_BASE} target="_blank" rel="noopener" className="flex items-center gap-2 text-white hover:text-[#E8D9A8]"><Phone className="w-4 h-4 text-[#E8D9A8]" /> {u("whatsappBtn")} {WA_DISPLAY}</a><a href="https://www.instagram.com/skn" target="_blank" rel="noopener" className="flex items-center gap-2 text-white hover:text-[#E8D9A8]"><Instagram className="w-4 h-4 text-[#E8D9A8]" /> Instagram @hiya.skn</a><a href="https://www.tiktok.com" target="_blank" rel="noopener" className="flex items-center gap-2 text-white hover:text-[#E8D9A8]"><Music2 className="w-4 h-4 text-[#E8D9A8]" /> TikTok @hiya.skn</a><p className="flex items-center gap-2 text-white"><MapPin className="w-4 h-4 text-[#E8D9A8]" /> {u("deliveryEverywhere")}</p></div></div><div><p className="font-bold text-white text-sm tracking-widest">{u("linksTitle")}</p><div className="mt-3 flex flex-wrap gap-2 text-sm"><a href="#collection" className="px-3 py-1.5 rounded-full border border-white/50 text-white hover:bg-white/10">{u("collectionNav")}</a><a href="#kifach" className="px-3 py-1.5 rounded-full border border-white/50 text-white hover:bg-white/10">{u("howNav")}</a><a href="#faq" className="px-3 py-1.5 rounded-full border border-white/50 text-white hover:bg-white/10">{u("faqNav")}</a></div><p className="text-xs mt-4 flex items-center gap-1 text-white"><Heart className="w-3.5 h-3.5 text-[#E8D9A8]" /> {u("madeWithLove")}</p></div><div><p className="font-bold text-white text-sm tracking-widest">{u("newsletterTitle")}</p><p className="mt-3 text-sm leading-relaxed text-white">{u("newsletterDesc")}</p><form onSubmit={submitNewsletter} className="mt-3 flex gap-2"><label className="sr-only" htmlFor="newsletter-email">{u("newsletterPlaceholder")}</label><input id="newsletter-email" type="email" value={newsletterEmail} onChange={e=>{setNewsletterEmail(e.target.value); setNewsletterState("idle"); setNewsletterMsg("");}} placeholder={u("newsletterPlaceholder")} className="min-w-0 flex-1 rounded-full bg-white px-4 py-3 text-sm font-medium text-[#1A1A1A] outline-none" /><button type="submit" disabled={newsletterState==="sending"} className="flex shrink-0 items-center gap-1.5 rounded-full bg-[#C9A227] px-4 py-3 text-sm font-bold text-[#3D0710] disabled:opacity-60"><Send className="h-4 w-4" /> {newsletterState==="sending" ? "…" : u("newsletterBtn")}</button></form>{newsletterMsg && <p className={`mt-2 text-[13px] font-bold ${newsletterState==="done" ? "text-[#E8D9A8]" : "text-white"}`}>{newsletterMsg}</p>}</div></div><div className="border-t border-white/20 py-4 text-center text-xs text-white">{u("rights")} {new Date().getFullYear()} {u("rightsEnd")}</div></footer>
      <a href="https://wa.me/212605770105" target="_blank" rel="noopener" aria-label="Commander sur WhatsApp" className="wa-pulse fixed bottom-24 right-5 z-50 w-[58px] h-[58px] rounded-full bg-[#25D366] text-white flex items-center justify-center shadow-2xl hover:scale-105 transition-transform md:bottom-5"><MessageCircle className="w-7 h-7" /><span className="absolute -top-1 -left-1 w-4 h-4 rounded-full bg-[#C9A227] border-2 border-white" /></a>

      <nav className="fixed inset-x-0 bottom-0 z-40 border-t border-[#C9A227]/30 bg-white/95 backdrop-blur md:hidden" aria-label="Mobile navigation">
        <div className="grid grid-cols-5 py-2 text-[10px] font-bold text-[#1A1A1A]">
          <a href="#top" className="flex flex-col items-center gap-0.5 py-1"><Home className="h-5 w-5 text-[var(--burgundy)]" />{u("homeNav")}</a>
          <a href="#collection" className="flex flex-col items-center gap-0.5 py-1"><ShoppingBag className="h-5 w-5 text-[var(--burgundy)]" />{u("shopNav")}</a>
          <button onClick={()=>setCartOpen(true)} className="relative flex flex-col items-center gap-0.5 py-1"><ShoppingBag className="h-5 w-5 text-[var(--burgundy)]" />{u("cartBtn")}{cartCount>0 && <span className="absolute top-0 right-5 flex h-[18px] min-w-[18px] items-center justify-center rounded-full bg-[#C9A227] px-1 text-[10px] text-[#3D0710]">{cartCount}</span>}</button>
          <a href={WHATSAPP_BASE} target="_blank" rel="noopener" className="flex flex-col items-center gap-0.5 py-1"><MessageCircle className="h-5 w-5 text-[#25D366]" />{u("whatsappBtn")}</a>
          <button onClick={cycleLang} className="flex flex-col items-center gap-0.5 py-1"><Languages className="h-5 w-5 text-[var(--burgundy)]" />{u("langNav")} • {lang}</button>
        </div>
      </nav>

      {quickProduct && (
        <div className="fixed inset-0 z-[86] overflow-y-auto bg-black/70 pt-[max(1rem,var(--safe-area-inset-top))] pb-6 backdrop-blur-sm" role="dialog" aria-modal="true" aria-label={`${tr(quickProduct.name,lang)} ${u("quickView")}`}>
          <div className="min-h-full flex items-center justify-center px-4"><div className="w-full max-w-[860px] overflow-hidden rounded-[24px] bg-white shadow-2xl">
            <div className="flex items-center justify-between gap-3 border-b border-[#EDEDEF] px-5 py-4"><p className="font-display text-[22px] font-bold text-[#1A1A1A] [overflow-wrap:anywhere]">{tr(quickProduct.name,lang)} • {u("quickView")}</p><button onClick={()=>setQuickView(null)} className="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-[#F9F3E8] text-[#5B0A1A]" aria-label={u("close")}><X className="h-5 w-5" /></button></div>
            <div className="grid gap-5 p-5 sm:grid-cols-2">
              <div className="overflow-hidden rounded-[20px] bg-[#FFF8EC]"><img src={quickProduct.img} alt={tr(quickProduct.name,lang)} className="aspect-[4/3.4] w-full object-cover" /></div>
              <div><p className="text-sm italic text-[#8A8A8E]">{tr(quickProduct.tagline,lang)}</p><p className="mt-2 text-[22px] font-bold text-[var(--burgundy)]">{priceFor(quickProduct, sizes[quickProduct.id]||quickProduct.sizes[0])} DH <span className="text-sm font-bold text-[#8A8A8E] line-through">{oldFor(quickProduct, sizes[quickProduct.id]||quickProduct.sizes[0])} DH</span></p><p className="mt-3 text-sm leading-relaxed text-[#5A5A5E] [overflow-wrap:anywhere]">{tr(quickProduct.bio,lang)}</p>
                <p className="mt-4 text-[11px] font-bold tracking-widest text-[#5A5A5E]">{u("sizeLabel")}</p><div className="mt-2 flex flex-wrap gap-2">{quickProduct.sizes.map(s=>(<button key={s} onClick={()=>setSizes(prev=>({...prev,[quickProduct.id]:s}))} aria-pressed={(sizes[quickProduct.id]||quickProduct.sizes[0])===s} className={`rounded-full border px-4 py-2 text-[13px] font-bold ${(sizes[quickProduct.id]||quickProduct.sizes[0])===s ? "bg-[var(--burgundy)] text-white border-[var(--burgundy)]" : "bg-white border-[#EDEDEF] text-[#1A1A1A]"}`}>{s}</button>))}</div>
                <div className="mt-4 flex items-center gap-2"><span className="text-[13px] font-bold text-[#1A1A1A]">{u("totalLabel")}</span><div className="flex items-center gap-1 rounded-full bg-[#F9F3E8] p-1"><button onClick={()=>setQtys(prev=>({...prev,[quickProduct.id]:Math.max(1,(prev[quickProduct.id]||1)-1)}))} className="flex h-8 w-8 items-center justify-center rounded-full bg-white" aria-label={u("decQty")}><Minus className="h-4 w-4" /></button><span className="w-7 text-center font-bold">{qtys[quickProduct.id]||1}</span><button onClick={()=>setQtys(prev=>({...prev,[quickProduct.id]:Math.min(quickProduct.stock,(prev[quickProduct.id]||1)+1)}))} className="flex h-8 w-8 items-center justify-center rounded-full bg-white" aria-label={u("incQty")}><Plus className="h-4 w-4" /></button></div></div>
                <div className="mt-4 grid grid-cols-2 gap-2"><button onClick={()=>{ addToCart(quickProduct); setQuickView(null); }} className="btn-gold rounded-full py-3 text-sm font-bold flex items-center justify-center gap-1.5"><ShoppingBag className="h-4 w-4" /> {u("addBtn")}</button><button onClick={()=>{ setQuickView(null); setViewer(quickProduct.id); setViewerAngle(0); setAutoRotate(true); }} className="rounded-full bg-[#1A1A1A] py-3 text-sm font-bold text-white flex items-center justify-center gap-1.5"><RotateCw className="h-4 w-4" /> 360°</button></div>
                <button onClick={()=>toggleWishlist(quickProduct)} className="mt-2 w-full rounded-full border border-[#8A6410] py-3 text-sm font-bold text-[var(--burgundy)] flex items-center justify-center gap-2"><Heart className={`h-4 w-4 ${wishlist.some(w=>w.productId===quickProduct.id)?"fill-[#5B0A1A]":""}`} /> {u("wishlistLabel")}</button>
              </div>
            </div>
          </div></div>
        </div>
      )}

      {viewerProduct && (
        <div className="fixed inset-0 z-[85] overflow-y-auto bg-black/80 pt-[max(1rem,var(--safe-area-inset-top))] pb-6 backdrop-blur-sm" role="dialog" aria-modal="true" aria-label={`${tr(viewerProduct.name,lang)} 360`}>
          <div className="min-h-full flex items-center justify-center px-4"><div className="w-full max-w-[760px] overflow-hidden rounded-[26px] bg-white shadow-2xl">
            <div className="flex items-center justify-between gap-3 border-b border-[#EDEDEF] px-5 py-4"><div className="min-w-0"><p className="flex items-center gap-2 font-display text-[24px] font-bold leading-tight text-[#1A1A1A]"><RotateCw className="h-5 w-5 text-[var(--burgundy)]" /><span className="[overflow-wrap:anywhere]">{tr(viewerProduct.name,lang)} • 360°</span></p><p className="text-xs text-[#5A5A5E]">{tr(viewerProduct.tagline,lang)}</p></div><button onClick={()=>setViewer(null)} className="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-[#F9F3E8] text-[#5B0A1A]" aria-label={u("close")}><X className="h-5 w-5" /></button></div>
            <div className="p-4 sm:p-6">
              <div className="relative overflow-hidden rounded-[22px] bg-[#FFF8EC] touch-none select-none" style={{perspective:"1100px"}}
                onPointerDown={(e)=>{ viewerDrag.current={startX:e.clientX,startAngle:viewerAngle}; setAutoRotate(false); (e.target as HTMLElement).setPointerCapture?.(e.pointerId); }}
                onPointerMove={(e)=>{ if(viewerDrag.current){ const dx=e.clientX-viewerDrag.current.startX; setViewerAngle(((viewerDrag.current.startAngle+dx*0.5)%360+360)%360); } }}
                onPointerUp={()=>{viewerDrag.current=null;}} onPointerCancel={()=>{viewerDrag.current=null;}}>
                <div style={{ transform:`rotateY(${viewerAngle}deg) scale(${1+Math.abs(Math.sin(viewerAngle*Math.PI/180))*0.06})`, transformStyle:"preserve-3d" }}><img src={viewerProduct.img} alt={tr(viewerProduct.name,lang)} className="aspect-[4/3] w-full object-cover" draggable={false} /></div>
                <span className="absolute left-3 top-3 rounded-full bg-[var(--burgundy)] px-3 py-1 text-[11px] font-bold text-white shadow">360° • {Math.round(viewerAngle)}°</span>
              </div>
              <p className="mt-3 flex items-center justify-center gap-2 text-center text-[13px] font-bold text-[#5A5A5E]"><Hand className="h-4 w-4 text-[#8A6410]" /><span className="[overflow-wrap:anywhere]">{u("dragHintModal")}</span></p>
              <div className="mt-4 flex flex-col gap-3 sm:flex-row sm:items-center"><label className="flex flex-1 items-center gap-3 text-[12px] font-bold text-[#1A1A1A]">{u("angleLabel")}<input type="range" min={0} max={360} value={Math.round(viewerAngle)} onChange={(e)=>{ setViewerAngle(Number(e.target.value)); setAutoRotate(false); }} className="h-2 flex-1 cursor-pointer accent-[#5B0A1A]" /><span className="w-12 text-right">{Math.round(viewerAngle)}°</span></label><button onClick={()=>setAutoRotate(v=>!v)} className="flex items-center justify-center gap-2 rounded-full bg-[var(--burgundy)] px-4 py-2.5 text-[13px] font-bold text-white">{autoRotate ? <Pause className="h-4 w-4" /> : <Play className="h-4 w-4" />}{u("autoRotate")}</button></div>
              <p className="mt-4 text-center text-[13px] leading-relaxed text-[#5A5A5E] [overflow-wrap:anywhere]">{tr(viewerProduct.bio,lang)}</p>
              <div className="mt-4 flex flex-wrap justify-center gap-2"><button onClick={()=>setViewer(null)} className="btn-secondary-gold rounded-full px-5 py-3 text-sm">{u("backToCollection")}</button><a href={waForProduct(viewerProduct)} target="_blank" rel="noopener" className="flex items-center gap-2 rounded-full bg-[#25D366] px-5 py-3 text-sm font-bold text-white"><MessageCircle className="h-4 w-4" /> {u("orderWA")}</a></div>
            </div>
          </div></div>
        </div>
      )}

      {cartOpen && (
        <div className="fixed inset-0 z-[80] overflow-y-auto pt-[max(1rem,var(--safe-area-inset-top))] pb-0"><div className="min-h-full flex items-stretch justify-end"><button aria-label={u("closeCart")} onClick={()=>setCartOpen(false)} className="absolute inset-0 bg-black/55" /><aside className="relative w-full max-w-[420px] bg-white min-h-full flex flex-col shadow-2xl"><div className="flex items-center justify-between px-5 py-4 border-b border-[#EDEDEF]"><div><h3 className="font-display font-bold text-[26px] leading-none text-[#1A1A1A]">{u("cartTitle")}</h3><p className="text-xs text-[#5A5A5E] mt-1">{cartCount} {u("cartSub")}</p></div><button onClick={()=>setCartOpen(false)} className="w-9 h-9 rounded-full bg-[#F9F3E8] text-[#5B0A1A] flex items-center justify-center" aria-label={u("close")}><X className="w-5 h-5" /></button></div>
          <div className="px-5 pt-4"><GiftBlock compact /></div>
          <div className="flex-1 overflow-y-auto px-5 py-4 space-y-3">{cartDetailed.length===0 && <div className="text-center py-8"><div className="flex justify-center"><Sparkle className="h-12 w-12 text-[#C9A227]" /></div><p className="font-display font-bold text-[22px] mt-3 text-[#1A1A1A]">{u("cartEmpty")}</p><p className="text-sm text-[#5A5A5E] mt-1">{u("cartEmptySub")}</p><button onClick={()=>setCartOpen(false)} className="btn-gold mt-5 px-5 py-3 rounded-full font-bold text-sm">{u("shopCollection")}</button></div>}
            {cartDetailed.map((c)=>(<div key={`${c.productId}-${c.size}`} className="flex gap-3 bg-[#F9F3E8] rounded-2xl border border-[#EDEDEF] p-3"><img src={c.product.img} alt={tr(c.product.name,lang)} className="w-[72px] h-[72px] rounded-xl object-cover shrink-0 bg-[#FFF8EC]" /><div className="flex-1 min-w-0"><p className="font-bold text-[14px] leading-tight text-[#1A1A1A] [overflow-wrap:anywhere]">{tr(c.product.name,lang)}</p><p className="text-xs text-[#5A5A5E] mt-0.5">{u("sizeInCart")} {c.size} • {c.unitPrice} DH</p><div className="flex items-center justify-between mt-2"><div className="flex items-center gap-1 bg-white rounded-full p-0.5"><button onClick={()=>updateQty(c,-1)} className="w-7 h-7 rounded-full bg-[#F9F3E8] flex items-center justify-center text-[#1A1A1A]" aria-label={u("decQty")}><Minus className="w-3.5 h-3.5" /></button><span className="w-6 text-center text-sm font-bold text-[#1A1A1A]">{c.qty}</span><button onClick={()=>updateQty(c,1)} className="w-7 h-7 rounded-full bg-[#F9F3E8] flex items-center justify-center text-[#1A1A1A]" aria-label={u("incQty")}><Plus className="w-3.5 h-3.5" /></button></div><p className="font-bold text-[var(--burgundy)]">{c.unitPrice*c.qty} DH</p></div></div><button onClick={()=>removeItem(c)} className="self-start text-[#5A5A5E] hover:text-[#5B0A1A]" aria-label={`${u("remove")} ${tr(c.product.name,lang)}`}><X className="w-4 h-4" /></button></div>))}
            {giftUnlocked && cartDetailed.length>0 && <div className="rounded-2xl border border-[#8A6410] bg-[#FFF8EC] p-3 text-center text-[13px] font-bold text-[#5B0A1A] [overflow-wrap:anywhere]">{u("giftInCart")}</div>}
          </div>
          {cartDetailed.length>0 && <div className="border-t border-[#EDEDEF] px-5 py-4 bg-[#FFF8EC]"><div className="flex justify-between text-sm text-[#1A1A1A]"><span>{u("subtotal")}</span><span className="font-bold">{total} DH</span></div><div className="flex justify-between text-sm mt-1 text-[#5B0A1A]"><span>{u("youSave")}</span><span className="font-bold">−{savings} DH</span></div><div className="flex justify-between mt-2 pt-2 border-t border-dashed text-[#1A1A1A]"><span className="font-bold">{u("totalWord")}</span><span className="font-bold text-[20px] text-[var(--burgundy)]">{total} DH</span></div><p className="text-[11px] text-[#5A5A5E] mt-1">{u("deliveryNote")}</p><a href={waForCart()} target="_blank" rel="noopener" className="mt-3 w-full bg-[#25D366] text-white py-3.5 rounded-full font-bold text-sm flex items-center justify-center gap-2"><MessageCircle className="w-5 h-5" /> {u("orderViaWA")}</a><button onClick={clearCart} className="w-full mt-2 py-2 text-xs font-bold text-[#5A5A5E] underline underline-offset-4">{u("clearCart")}</button></div>}
        </aside></div></div>
      )}
    </div>
  );
}
