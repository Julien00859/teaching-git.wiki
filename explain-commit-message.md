# Message de commit

Au moment de créer un nouveau commit, git demande à l'utilisateur de décrire
les changements effectués via le *message de commit*. La rédaction de ces
messages peut sembler fastidieuse voire inutile, aussi bien aux novices qu'aux
personnes plus exprimentés, mais est d'une importance capitale pour mener à
bien un projet de développement informatique sur le long terme.

<!-- intro -->

## Origine

Git a été développé afin de rendre possible la collaboration à grande échelle
sur le noyau Linux. Avant d'utiliser git, les développeurs du noyau
collaboraient à l'aide de mailing-list, ils discutaient des changements à venir
ou en cours via mail et s'échangeaient du code en pièce jointe.

Le développement d'une nouvelle fonctionnalité commençait par envoyer un email
à tout le monde qui avait souscrit à la mailing-list pour décrire les nouveaux
besoins. Si vous trouviez un bug dans le kernel, vous pouviez envoyer un mail à
cette mailing-list pour décrire le bug et demander à ce qu'il soit corrigé.
Quiconque intéressé pouvait alors "répondre à tous" sur cet email et ouvrir une
discussion autours de la fonctionnalité à développer ou du bug à corriger.
Après quelques jours, quelqu'un répondait à la suite d'email avec un *patch*,
c'est à dire une archive compressée (un `.zip`) qui contenait l'ensemble des
*diff* à appliquer aux fichiers sources du kernel. Les autres développeurs
répondaient avec cet email pour donner leur avis sur les changements dans le
but d'arriver à la meilleure solution. Une fois le patch approuvé par tout le
monde (enfin surtout par Linus), il pouvait être appliqué sur le kernel et
inclus dans les nouvelles versions.

Dans le lot, le développeur qui avait pris la peine de proposer un patch ne
devait pas se contenter de répondre un email vide avec le code en pièce jointe.
Il avait aussi la responsabilité de résumer les discussions préalable et
d'apporter des possibles éclairsissement sur son code. L'idée générale étant de
faire gagner du temps à tout le monde (et surtout à Linus) en rappelant le
contexte, les besoins et en apportant des explications quant à l'implémentation
si ce n'était pas trivial.

Comme git a été développé avec comme objectif d'être utilisé par les
contributeurs du kernel Linux, cette idée d'accompagner chaque contribution par
un message explicatif a été reprise et a donné les messages de commit.

## Structure

À la manière des emails dont les messages sont inspirés, un message de commit
se décompose en 2 parties: le titre et un corps. Le titre s'insprire des sujets
pour les emails tandis que le corps s'insprire du corps des emails. Le corps du
message peut contenir plusieurs paragraphes de texte qui apportent toutes les
infos nécessaire à la compréhension du commit. Le corps du message peut se
terminer par un pied de page où sont repris différentes meta-informations, par
exemple une liste de co-contributeurs, des notes en bas de page ou encore des
références vers des numéros de tickets ou des issues.

	type(scope): titre sous 50 caractères............

	Corps avec plusieurs paragraphes, chaque ligne sous 72 caractères......
	et qui rappelle le contexte, explique pourquoi les changements sont....
	nécessaires et apporte des éclairsissements si le code est compliqué...

	Après le corps on peut retrouver une série de références, notez que....
	certains [mots-clés] sont automatiquement reconnus par github..........

	[mots-clés]: https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/using-keywords-in-issues-and-pull-requests

### Titre

Le titre doit être un résumé concis et de préférence sous 50 caractères du
contenu du commit. Normalement, il s'agit d'une phrase à l'infinitif en
français (à l'impératif en anglais) qui peut compléter la phrase "Thanks to
this commit we can ...", par exemple "*Thanks to this commit we can* fix bad
smtp To headers for unicode addresses".

Selon les organisations, les titres des commits peuvent suivre un format précis
où le *type* du changement et *l'endroit* du changement doivent être
systématiquement écris. Par exemple en suivant la convention de [contentional
commits], le précédent titre deviendrait "fix(smtp): bad To header for unicode
addresses". En suivant la convention en vigueur à [Odoo], il deviendrait "[FIX]
smtp: bad To headers for unicode addresses".

### Corps

<!-- todo -->

### Pied de page

En pied de page (footer, trailer) peuvent se trouver toutes une série de
méta-information libres au format "Clé: valeur". On y retrouve:

* Les références vers les issues et les PR de Github.
* Les références vers les tâches ou les tiquets dans les autres logiciels de
  gestion.
* Les références vers les autres commits liés au commit présent.
* Le nom des co-auteurs et de ceux qui ont review.

Dans le cas où notre commit est lié au ticket numéro 123 dans Jira et qu'il
vient également cloturer l'issue 172 et la pull-request 173 dans Github, on
écrira:

	Closes: #172
	Closes: #173
	JRA-123

Notez que pour éviter que le numéro d'un ticket dans un logiciel externe soit
reconnu (à tord) comme le numéro d'une issue ou d'une PR dans Github, la
convention est d'accoler le numéro avec un tiret plutôt que deux-points.

Dans le cas où notre commit est en relation avec un commit provenant d'une
autre branche ou d'un autre projet, on écrira:

	Reference-to: orga/repo:1a2bc3 (fix bad smtp To header for unicode address)

Dans le cas où notre collègue John Doe nous a beaucoup aidé dans la conception
ou la réalisation du travail et qu'on souhaiter l'accréditer, on écrira:

	Co-authored-by: John Doe <john.doe@example.com>

Comme ces champs sont libres, il n'existe pas de registre officiel où
l'ensemble des clés possibles sont regroupés. Ces quelques précédents exemples
ne sont que quelques exemples assez répandu.

Nous pouvons aussi citer `Helper-By`, `Acked-By` et `Signed-off-by` pour
respectivement accréditer quelqu'un qui a aidé pendant le développement, ceux
qui ont review la PR et celui qui prend la responsabilité légale des
changements.

## Utilisation

<!-- todo -->

[contentional commits]: https://www.conventionalcommits.org/en/v1.0.0/
[Odoo]: https://www.odoo.com/documentation/master/contributing/development/git_guidelines.html
