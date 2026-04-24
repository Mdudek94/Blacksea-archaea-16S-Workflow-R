# Blacksea-archaea-16S-Workflow-R

# 1.Exploration de l'objet phyloseq
phyloseq — accès aux slots, dimensions, structure
Afficher un résumé complet de l'objetprint() / summarize_phyloseq()
Extraire les 3 composants séparément en dataframesotu_table() tax_table() sample_data()
Connaître les dimensions : nb ASVs, nb échantillons, nb rangs taxontaxa() nsamples() rank_names()
Lister les niveaux taxonomiques disponibles et les variables de la metadata

# 2.Filtrage et nettoyage
phyloseq + dplyr — seuils, sous-ensembles, cohérence
Retirer les ASVs avec 0 reads dans tous les échantillonsfilter_taxa() prune_taxa()
Garder uniquement les Archaea (filtrer les bactéries éventuelles sur le rang Kingdom)subset_taxa()
Séparer les échantillons DNA et RNA en 2 objets phyloseq distinctssubset_samples()
Appliquer un seuil de prévalence : garder les ASVs présents dans ≥ 2 échantillons

# 3. Manipulation de tableaux — dplyr
dplyr — transformation, résumés, jointures
Depuis la metadata : calculer le nombre d'échantillons par profondeur et par moléculegroup_by() summarise() count()
Calculer les reads totaux par échantillon, ajouter comme colonne à la metadatamutate() rowSums()
Extraire le top 10 des ASVs les plus abondants (toutes profondeurs confondues)arrange() slice_max()
Passer la table OTU en format long pour ggplot2pivot_longer() (tidyr)

# 4.Diversité alpha
phyloseq + vegan — richesse, Shannon, evenness
Calculer Shannon, Simpson, Chao1 par échantillonestimate_richness()
Joindre les indices à la metadata et visualiser en fonction de la profondeurleft_join() ggplot()
Comparer alpha-diversité DNA vs RNA par profondeur (boxplot ou courbe)
Test statistique : différence DNA/RNA ou entre zones redoxkruskal.test() wilcox.test()

# 5. Diversité bêta & ordination
vegan + phyloseq — distances, PCoA, PERMANOVA
Normaliser (raréfaction ou transformation CLR/relative)rarefy_even_depth() transform_sample_counts()
Calculer la distance Bray-Curtis et faire une PCoAordinate() distance()
Plot de l'ordination coloré par profondeur/zone redoxplot_ordination()
PERMANOVA : est-ce que la profondeur explique la structure des communautés ?adonis2() (vegan)

# 6. Composition taxonomique & visualisation
phyloseq + ggplot2 — barplots, heatmaps, profils de profondeur
Agréger au rang Phylum ou Classe, calculer les abondances relativestax_glom() transform_sample_counts()
Barplot empilé par échantillon (DNA vs RNA) ordonnés par profondeur
Heatmap des top ASVs en fonction de la profondeurgeom_tile() scale_fill_viridis()
Courbe de distribution verticale (abondance vs profondeur) pour les phyla dominants
