ConditionalField Attribute
==========================

Attribute to show/hide or disable/enable a field based on a bunch of conditions.

**Parameters:**
	- ``ConditionType`` conditionType: How to evaluate the the specified booleans
	- `optional`, ``ConditionResult`` conditionResult: What happens to the property when the condition evaluates to true
	- `optional`, ``object[]`` enumValues: The values of the enum to check, passed in the order of the conditions
	- `optional`, ``bool[]`` negatedValues: Specify which booleans to negate
	- `params`, ``string`` booleanNames: The names of the booleans to evaluate

The field will be shown when the result of the specified conditions return true::

	using UnityEngine;
	using EditorAttributes;
	
	public class AttributesExample : MonoBehaviour
	{
		[SerializeField] private bool condition01;
		[SerializeField] private bool condition02;
	
		[SerializeField, ConditionalField(ConditionType.AND, nameof(condition01), nameof(condition02))] 
		private int field;
	}
	
In this case we set the ``ConditionType`` to ``AND`` so the evaluation will be something like this:
``condition01 && condition02``

.. image:: ../../Media/ConditionalField01.gif

We can also set it to ``OR`` and it will evaluate like this:
``condition01 || condition02``

.. image:: ../../Media/ConditionalField02.gif

``NAND`` which will evaluate like this:
``!(condition01 && condition02)``

.. image:: ../../Media/ConditionalField03.gif

And ``NOR`` which evaluates like this:
``!(condition01 || condition02)``

.. image:: ../../Media/ConditionalField04.gif

On top of the ``ConditionType`` we can also specify a certain condition we want to negate by creating a ``bool`` array that must contain the 
the conditions we want to negate in the order we added them.
We set true for conditions we want to negate and set false for conditions we don’t::
	
	using UnityEngine;
	using EditorAttributes;
	
	public class AttributesExample : MonoBehaviour
	{
		[SerializeField] private bool condition01;
		[SerializeField] private bool condition02;
	
		[SerializeField, ConditionalField(ConditionType.AND, new bool[] { false, true }, nameof(condition01), nameof(condition02))] 
		private int field;
	}
	
So in this case we only negate `condition02` and the evaluation will be something like this:
``condition01 && !condition02``

.. image:: ../../Media/ConditionalField05.gif

By default the ConditionalField attribute will only show/hide fields, but you can also set it to only enable/disable fields, 
by setting the ``ConditionResult`` parameter to the value `EnableDisable`, like so::

	using UnityEngine;
	using EditorAttributes;
	
	public class AttributesExample : MonoBehaviour
	{
		[SerializeField] private bool condition01;
		[SerializeField] private bool condition02;
	
		[SerializeField, ConditionalField(ConditionType.AND, ConditionResult.EnableDisable, nameof(condition01), nameof(condition02))] 
		private int field;
	}
	
.. image:: ../../Media/ConditionalField06.gif


You can use enums by passing an ``object`` array containing the enum values. 
Make sure the enum values are passed in the same order as the enum conditions::

	using UnityEngine;
	using EditorAttributes;
	
	public class AttributesExample : MonoBehaviour
	{
		private enum ExampleEnum
		{
		    State01,
		    State02,
		    State03,
		    State04
		}
		
		[SerializeField] private ExampleEnum enumCondition01;
		[SerializeField] private ExampleEnum enumCondition02;
		
		[SerializeField, ConditionalField(ConditionType.AND, new object[] { ExampleEnum.State01, ExampleEnum.State02 }, nameof(enumCondition01), nameof(enumCondition02))]
		private int intField;
	}

.. image:: ../../Media/ConditionalField07.gif

On top of enums and booleans this attributes also supports Unity objects as conditions. Passing an Unity object as a condition by default returns ``true`` if is not null and ``false`` if it is. 

You can also mix multiple types of conditions at once like this::

	using UnityEngine;
	using EditorAttributes;
	
	public class AttributesExample : MonoBehaviour
	{
		private enum ExampleEnum
		{
		    State01,
		    State02,
		    State03,
		    State04
		}
		
		[SerializeField] private bool boolCondition;
		[SerializeField] private GameObject objectCondition;
		[SerializeField] private ExampleEnum enumCondition01;
		[SerializeField] private ExampleEnum enumCondition02;
		
		[SerializeField, ConditionalField(ConditionType.AND, new object[] { null, null, ExampleEnum.State01, ExampleEnum.State02 }, nameof(boolCondition), nameof(objectCondition), nameof(enumCondition01), nameof(enumCondition02))]
		private int intField;
	}

.. image:: ../../Media/ConditionalField08.gif

When using mixed conditions with enums you need to make sure the enum options match the condition placement, use the ``null`` keyword to skip other conditions. 
