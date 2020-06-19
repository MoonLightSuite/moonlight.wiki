A monitor in MoonLightis specified via a MoonLight script. 
Consider the following

signal { int nodeType;  real battery;  real temperature; } 
space { edges { int hop; real dist; }  } 
domain boolean;
formula atom = (nodeType==3);
formula P1 = atom reach(hop)[0, 1] {(nodeType==1) |  (nodeType==2)};
formula Ppar(int k) = atom reach(hop)[0, k] (nodeType== 2);

### Script Description 
The script (line 1) starts with the definition of the domains of input signal. We recall that STREL is interpreted over spatio-temporal signals. In our scenario, these values are: the type of node, the temperature level and the battery level.

As domains, the node type is represented by an integer (int) and the battery and temperature by real values (real). Spatial structures in STREL can change over time. This enables to model the behaviour of the mobile nodes in our example by updating edges and edge labels.
The edges can have more than one label with different domain. These are defined in line 2 of our example. 
In this case we have two labels:hop having type int domain, and dust with type real. Note that, if one is only interested in temporal properties, this part is omitted in the script. 

MoonLight,  like  STREL,  supports different semantics for monitoring.  A user can specify the desired one by indicating the specific monitoring domain(see line 3).

Currently, MoonLight supports qualitative (boolean) and quantitative(minmax) semantics of STREL.

After this initial declarations, a script contains the list of formulas that can be monitored (see lines 4-6). Formulas can have parameters that are instantiated when monitoring is performed. A formula can be used within another formula.



Syntax of formulas is summarized below. A more detailed description is avail-able at the tool web site. Formulas are built by using standard Boolean operators
MoonLight: A Lightweight Tool for Monitoring Spatio-Temporal Properties5(negation!, conjunction&, disjunction|, and implication=>) together with aset of temporal and spatial modalities.Atomic  expression  consists  ofBoolean expressionson  signal  variables  like,for instance,(battery > 0.5)or(nodeType == 2). As expected, the interpre-tation of atomic formulas depends on the domain of the monitoring.Temporal properties are specified via the standarduntilandsinceoper-ators  (see  e.g.  [19,18])  from  which  we  can  derive  the  futureeventuallyandalwaysoperators and the corresponding past variants,onceandhistorically.All  these  operators  may  take  an  interval  of  the  form[exp1,exp2]to  definewhere the property should be evaluated. such an interval can be omitted in caseof unbounded temporal operators.Spatial modalities, instead, arereachandescapeoperators, and the deriv-able operatorssomewhereandeverywhere. All these operators may be decoratedwith adistance expressionand adistance interval. The distance expression con-sists of an expression that is used to compute thelengthof an edge. If omitted,the real value1.0is used. Let us consider the following property of the script:P1 = (nodeType==3)reach(hop)[0, 1]{(nodeType==1)|(nodeType==2)}P1holds if from a node of type3(anend device), we can reach a node of type1or2(acoordinatoror a router), following a path in the spatial graph such thatthehopdistance along this path (i.e. its number of edges) is not bigger than 1.This property specifies that”end device should be directly connected to a routeror the coordinator”.Thereachoperator allows us to express properties related to the existenceof a path. The other operator of STREL,escape, can be used to express theability of move away from a given point. Let us consider the following property:P2 = escape(hop)[5,inf] (battery > 0.5)P2 states that from a given location, we can find a path of (hop) length atleast 5 such that all nodes along the path have a battery level greater than 0.5,i.e. that a message will be forwarded along a connection with no risk of powerfailure.To  specify  propertiesarounda  given  location,  operatorssomewhereandeverywherecan be used. For instance, we can consider the following property:P3 = somewhere(dist)[0,300] (battery > 0.5))P3 is satisfied (at a given location) whenever there is a node at a distance between0and300having  abatterygreater  than0.5.  In  this  formula  the  distanceis  computed  by  summing  the  valuedistof  traversed  edges.  Theeverywhereoperators works in a similar way, however it requires that its subformula holdsin all nodes satisfying the distance constraints.Note that bothreachandescapeare existential operators, as they predi-cate the existence of a path with certain properties, and all the properties are
6E. Bartocci, L. Bortolussi, M. Loreti, L. Nenzi, and S. Silvettiinterpreted at a given location, at a given time. Temporal and spatial operatorscan be nested as for example:PT1 = everywhere(dist)[0, 10]{eventually[0,5](battery > 0.5)}We show a second example later but for more details and examples aboutSTREL, we refer to [6] and the tool documentation.