# Synthèse d'Électronique Numérique et Microcontrôleurs

## 1. Fondamentaux Analogique vs Numérique

### Définitions essentielles
- **Quantité analogique** : Relève du domaine des valeurs continues (ex: une tension qui passe par une infinité de valeurs entre 0 et 15V)
- **Quantité numérique** : Relève du domaine des valeurs discrètes (ex: un codage sur n bits engendre un nombre limité de valeurs)

### Conversion Analogique-Numérique
La conversion d'un signal analogique vers un signal numérique nécessite deux opérations fondamentales :
- **Échantillonnage** : Prélèvement de valeurs à intervalles réguliers
- **Quantification** : Association de valeurs discrètes aux échantillons prélevés

## 2. Convertisseurs

### CNA (Convertisseur Numérique-Analogique)
- **Résolution** : 2^n où n est le nombre de bits en entrée
- **Types principaux** :
  - **CNA à entrées de poids binaires** : Utilise des résistances de valeurs différentes représentant les poids binaires des bits d'entrée
  - **CNA à réseau R/2R** : N'utilise que deux valeurs de résistances (avantage majeur)

### CAN (Convertisseur Analogique-Numérique)
- **Types principaux** :
  - **CAN simultané (flash)** : Utilise des comparateurs pour comparer le signal d'entrée à différentes tensions de référence
  - **CAN à rampe d'escalier** : Produit une tension de référence en forme d'escalier
  - **CAN de poursuite** : Utilise un compteur réversible
  - **CAN à approximations successives** : Méthode très répandue, temps de conversion constant
  - **CAN sigma-delta** : Quantifie sur un seul bit

### Caractéristiques de performance
- **Précision** : Comparaison de la sortie réelle avec la sortie idéale
- **Tension de décalage** : Déviation de la sortie réelle par rapport à la sortie idéale en ligne droite
- **Monoticité** : Un convertisseur est monotonique si sa sortie ne comporte aucune marche de descente
- **Temps d'établissement** : Intervalle requis pour se stabiliser après un changement

## 3. Microcontrôleurs (μC)

### Définition et composants
- Circuit intégré compact pouvant fonctionner de façon autonome après programmation
- Composé de :
  - **Processeur** : Cerveau traitant les données
  - **Mémoires** :
    - Mémoire de programme (non-volatile)
    - Mémoire de données (volatile)
  - **Interfaces d'E/S** : Pour échanger avec le monde extérieur

### Architectures
- **Architecture Harvard** : Mémoire de programme et mémoire de données séparées
- **Architecture Von Neumann** : Une seule mémoire pour le programme et les données

### Périphériques intégrés communs
- **CAN/CNA** : Pour convertir les signaux analogiques/numériques
- **Timers** : Permettent de mesurer des durées et générer des interruptions
- **Ports GPIO** : Entrées/sorties à usage général
- **PWM** : Modulation de Largeur d'Impulsion (simulation de tensions analogiques)
- **Bus de communication** : I²C, SPI, UART, etc.

### PWM (Pulse Width Modulation)
- Technique permettant de simuler des tensions analogiques avec des sorties numériques
- Génère un signal carré dont on contrôle le rapport cyclique
- Rapport cyclique de 50% = tension moyenne à mi-chemin entre 0 et Vmax

## 4. Programmation des Microcontrôleurs

### Structure générale du code
1. **Initialisation** :
   - Configuration des GPIO
   - Déclaration des variables globales
   - Initialisation des périphériques
   - Configuration des interruptions

2. **Boucle principale** :
   - Lecture des entrées
   - Traitement des données
   - Mise à jour des sorties

3. **Fonctions d'interruption** :
   - Code exécuté lorsque certains événements surviennent

### Gestion du temps
- **Sleep** : Bloque le fonctionnement du μC pendant une durée définie
- **Timer** : Déclenche une action après un temps défini sans bloquer le μC
- Avantages du timer : Plus précis, permet l'exécution d'autres tâches pendant le décompte

### Machine à états
- Architecture de programmation pour gérer des processus séquentiels
- Composée d':
  - **États** : Situations dans lesquelles le système peut se trouver
  - **Transitions** : Instructions qui spécifient vers quel état passer en fonction des événements

## 5. Communication

### Protocoles de communication
- **I²C** : Bus de communication série synchrone (SCL et SDA)
- **SPI** : Bus de communication série synchrone (SCLK, SS, MOSI, MISO)
- **UART/USART** : Communication série asynchrone
- **RS-232/RS-485** : Standards de communication série

### Communication sans fil (pour Raspberry Pi Pico W)
- Connexion Wi-Fi
- HTTP/HTTPS pour l'envoi de données vers des serveurs
- Création de serveurs web embarqués

## 6. Concepts de traitement du signal

### Représentation temporelle vs fréquentielle
- Un signal peut être représenté dans le domaine temporel ou fréquentiel
- La Transformée de Fourier permet de passer d'une représentation à l'autre

### Représentation spectrale
- **Spectre unilatéral** : Décomposition en cosinus et sinus (coefficients ak et bk)
- **Spectre bilatéral** : Utilisation de l'exponentielle complexe (coefficients ck)

### Formules d'Euler
- cos(θ) = (e^(jθ) + e^(-jθ))/2
- sin(θ) = (e^(jθ) - e^(-jθ))/(2j)

## 7. Méthode d'intégration de Simpson

La méthode de Simpson est une technique d'intégration numérique qui approxime l'intégrale d'une fonction en utilisant des polynômes de degré 2 (paraboles).

### Formule de Simpson
Pour une fonction f(x) sur l'intervalle [a,b] divisé en n sous-intervalles (n doit être pair), avec h = (b-a)/n :

∫[a,b] f(x)dx ≈ (h/3) × [f(x₀) + 4f(x₁) + 2f(x₂) + 4f(x₃) + ... + 2f(xₙ₋₂) + 4f(xₙ₋₁) + f(xₙ)]

Où :
- x₀ = a, xₙ = b
- xᵢ = a + i×h pour i = 0, 1, 2, ..., n
- Les coefficients suivent le motif : 1, 4, 2, 4, 2, ..., 4, 1

### Erreur d'approximation
L'erreur de la méthode de Simpson est de l'ordre de O(h⁴), ce qui la rend plus précise que la méthode des trapèzes (ordre O(h²)).

## 8. Tables de Karnaugh

Les tables de Karnaugh sont un outil graphique permettant de simplifier les expressions logiques booléennes.

### Principes fondamentaux
- Représentation tabulaire des fonctions booléennes
- Les cases adjacentes diffèrent d'un seul bit (code Gray)
- Les regroupements de 2ⁿ cases (1, 2, 4, 8, 16...) permettent d'éliminer des variables

### Règles de simplification
1. Identifier les groupes de cellules contenant des 1 (ou des 0 pour la forme produit de sommes)
2. Regrouper les cellules adjacentes en groupes de taille 2ⁿ (le plus grand possible)
3. Un même 1 peut être utilisé dans plusieurs groupes
4. Chaque groupe élimine une variable
5. Couvrir tous les 1 avec le minimum de groupes

### Avantages
- Visualisation claire des simplifications possibles
- Gestion efficace des termes redondants
- Identification facile des implicants premiers essentiels

### Limites
- Efficaces pour les fonctions jusqu'à 5-6 variables
- Au-delà, d'autres méthodes comme Quine-McCluskey sont préférables