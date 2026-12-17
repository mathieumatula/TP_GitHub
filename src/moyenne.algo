<?xml version='1.0' encoding='UTF-8'?>
<Algo>
  <description texte="Calcul de moyenne de trois notes" courant="VARIABLES" />
  <fonction fctcode="" fctetat="inactif" />
  <repere repetat="inactif" repcode="-10#10#-10#10#2#2" />
  <item algoitem="VARIABLES" code="100#declarationsvariables">
    <item algoitem="a EST_DU_TYPE NOMBRE" code="1#NOMBRE#a" />
    <item algoitem="b EST_DU_TYPE NOMBRE" code="1#NOMBRE#b" />
    <item algoitem="c EST_DU_TYPE NOMBRE" code="1#NOMBRE#c" />
    <item algoitem="m EST_DU_TYPE NOMBRE" code="1#NOMBRE#m" />
  </item>
  <item algoitem="DEBUT_ALGORITHME" code="101#debutalgo">
    <item algoitem="AFFICHER &quot;Calcul de moyenne sur 20&quot;" code="4#Calcul de moyenne sur 20#1" />
    <item algoitem="AFFICHER &quot;Entrer la note a&quot;" code="4#Entrer la note a#1" />
    <item algoitem="LIRE a" code="2#a#pasliste" />
    <item algoitem="AFFICHER &quot;Entrer la note b&quot;" code="4#Entrer la note b#1" />
    <item algoitem="LIRE b" code="2#b#pasliste" />
    <item algoitem="AFFICHER &quot;Entrer la note c&quot;" code="4#Entrer la note c#1" />
    <item algoitem="LIRE c" code="2#c#pasliste" />
    <item algoitem="SI (a&lt;0 OU a&gt;20 OU b&lt;0 OU b&gt;20 OU c&lt;0 OU c&gt;20) ALORS" code="6#a&lt;0 OU a&gt;20 OU b&lt;0 OU b&gt;20 OU c&lt;0 OU c&gt;20">
      <item algoitem="DEBUT_SI" code="7#debutsi" />
      <item algoitem="AFFICHER &quot;Erreur : note hors intervalle [0,20]&quot;" code="4#Erreur : note hors intervalle [0,20]#1" />
      <item algoitem="FIN_SI" code="8#finsi" />
      <item algoitem="SINON" code="9#sinon">
        <item algoitem="DEBUT_SINON" code="10#debutsinon" />
        <item algoitem="m PREND_LA_VALEUR (a+b+c)/3" code="5#m#(a+b+c)/3#pasliste" />
        <item algoitem="AFFICHER &quot;Moyenne :&quot;" code="4#Moyenne :#1" />
        <item algoitem="AFFICHER m" code="3#m#1#pasliste" />
        <item algoitem="SI (m&gt;=10) ALORS" code="6#m&gt;=10">
          <item algoitem="DEBUT_SI" code="7#debutsi" />
          <item algoitem="AFFICHER &quot;Admis&quot;" code="4#Admis#1" />
          <item algoitem="FIN_SI" code="8#finsi" />
          <item algoitem="SINON" code="9#sinon">
            <item algoitem="DEBUT_SINON" code="10#debutsinon" />
            <item algoitem="AFFICHER &quot;Non admis&quot;" code="4#Non admis#1" />
            <item algoitem="FIN_SINON" code="11#finsinon" />
          </item>
        </item>
        <item algoitem="FIN_SINON" code="11#finsinon" />
      </item>
    </item>
  </item>
  <item algoitem="FIN_ALGORITHME" code="102#finalgo" />
</Algo>