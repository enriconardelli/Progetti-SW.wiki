&gt;?xml version="1.0" encoding="UTF-8"?>
&gt;scxml xmlns="http://www.w3.org/2005/07/scxml" version="1.0" initial="one">
	&gt;datamodel>
		&gt;data id="alfa" expr="true" />
		&gt;data id="beta" expr="true" />
		&gt;data id="gamma" expr="false" />
	&gt;/datamodel>
	&gt;state id="one">
		&gt;transition event="star" cond="alfa" target="two">
			&gt;assign location="alfa" expr="false" />
			&gt;assign location="beta" expr="false" />
		&gt;/transition>
		&gt;transition event="circle" cond="beta" target="three">
			&gt;assign name="alfa" expr="true" />
			&gt;log name="una prima azione" />
		&gt;/transition>
	&gt;/state>
	&gt;state id="two">
		&gt;transition event="square" target="three">
			&gt;log name="una seconda azione" />
		&gt;/transition>
	&gt;/state>
	&gt;state id="three">
		&gt;transition event="plus" target="one">
			&gt;assign name="alfa" expr="false" />
		&gt;/transition>
		&gt;transition event="minus" target="one">
			&gt;assign name="alfa" expr="true" />
		&gt;/transition>
	&gt;/state>
&gt;/scxml>