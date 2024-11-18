# **Projet Klavier**

## **Beta**

### **État d'avancement**

Nous avons implémenté plusieurs nouvelles fonctionnalités :  
- **Colorpicker**  
- **Souris**  
- **Plus de macros**  

L'esthétique de l'application a été aussi améliorée et un mode sombre a été mis en place, de même il est possible de sélectionner le layout (AZERTY/QWERTY) de l'ordinateur cible dans les paramètres. Les préférences sont sauvegardées.

**Prochaines étapes** :  
- Mémoriser les macros sélectionnées par l'utilisateur.  
- Améliorer la souris.  
- Gérer la verticalité (compatibilité portrait/paysage).  
- Résoudre les petits bugs et effectuer des optimisations.  

---

### **Modifications éventuelles**

Après analyse, nous avons constaté une limitation concernant la personnalisation et le nombre de paramètres associée. Nous avons décidé de regrouper tous les paramètres sur une seule page.

---

### **Scénario**

#### **1. Découverte de l'application (sur tablette)**

Étapes proposées :  
1. **Connexion physique** du microcontrôleur (microcontrôleur → tablette).  
2. **Connexion Bluetooth** du microcontrôleur (microcontrôleur → ordinateur).  
3. Exploration de la page principale :  
   - Découverte du clavier (auto-complétion).  
   - Utilisation de la souris (clic gauche/droit, défilement).  
   - Utilisation des macros (présélectionnées et ajoutées).  
   - Test du **ColorPicker**.  
   - Paramètres : essai du mode sombre et des layouts clavier.  

#### **2. Test d'écriture sur différents appareils dans différentes positions**

**Scénario de test :**  
Une dictée de deux phrases est réalisée dans les situations suivantes :  
- Sur tablette, **position assise**.  
- Sur tablette, **position debout**.  
- Sur téléphone, **position assise**.  
- Sur téléphone, **position debout**.  

---

### **Questions à poser aux utilisateurs**

Voici les questions prévues pour recueillir des retours utilisateurs :  
1. Quels sont vos ressentis concernant la **vitesse d'écriture** et la **maniabilité de la souris** ?  
2. Quels sont vos ressentis concernant la **maniabilité de la souris** ?
2. **Classez les différentes situations** testées selon votre préférence.  
3. Dans quelles situations vous verriez-vous utiliser cette application ?  
4. Sur une échelle de 1 à 10, comment évalueriez-vous la **facilité d'emploi** de l'application ?  
