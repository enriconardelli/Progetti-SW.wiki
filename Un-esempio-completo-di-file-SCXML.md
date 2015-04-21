&lt;?xml version="1.0" encoding="UTF-8"?>
&lt;scxml xmlns="http://www.w3.org/2005/07/scxml" version="1.0" initial="one">
	&lt;datamodel>
		&lt;data id="alfa" expr="true" />
		&lt;data id="beta" expr="true" />
		&lt;data id="gamma" expr="false" />
	&lt;/datamodel>
	&lt;state id="one">
		&lt;transition event="star" cond="alfa" target="two">
			&lt;assign location="alfa" expr="false" />
			&lt;assign location="beta" expr="false" />
		&lt;/transition>
		&lt;transition event="circle" cond="beta" target="three">
			&lt;assign name="alfa" expr="true" />
			&lt;log name="una prima azione" />
		&lt;/transition>
	&lt;/state>
	&lt;state id="two">
		&lt;transition event="square" target="three">
			&lt;log name="una seconda azione" />
		&lt;/transition>
	&lt;/state>
	&lt;state id="three">
		&lt;transition event="plus" target="one">
			&lt;assign name="alfa" expr="false" />
		&lt;/transition>
		&lt;transition event="minus" target="one">
			&lt;assign name="alfa" expr="true" />
		&lt;/transition>
	&lt;/state>
&lt;/scxml>