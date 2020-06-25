**AJUI_Animate_Info** ( ) -> String :
Retourne le numéro de version du composant.

**New Animation** ( ) -> Object :
Retourne un objet qui contient l’ensemble des fonctions membres utilisables (Effets).

**AJUI_Animate** ( ) -> Class :
Cette méthode remplace New Animation à partir de la V18R3, elle permet de retourner la classe Animation. Les fonctions de la classe sont identiques aux formules

**formGetObjectsCoordinates** ( ) :
Cette méthode 4D récupère dans la variable objet **Form.AJUI_Animate_formObjects** l’ensemble des objets du formulaire courant ainsi que leurs coordonnées.

**formResetObjectsCoordinates** ( ) : 
Cette méthode 4D déplace l’ensemble des objets du formulaire en utilisant les coordonnées stockées dans la variable objet **Form.AJUI_Animate_formObjects**.

**stopAnimation** ( ) : 
Nettoie tous les ids des process dans le storage (AJUI_AnimateProcess_col)