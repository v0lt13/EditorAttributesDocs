AnimatorStateDropdown Attribute
===============================

Attribute to display a dropdown of animator state paths

**Parameters:**
	- `optional`, ``string`` animatorFieldName: The ``Animator`` or ``RuntimeAnimatorController`` from which to get the states

If the attribute is attached to a ``string`` it will get the state path, if is attached to an ``int`` it will get the state path hash::

	using UnityEngine;
	using EditorAttributes;
	
	public class AttributesExample : MonoBehaviour
	{
		[SerializeField] private Animator animator;

		[SerializeField, AnimatorStateDropdown(nameof(animator))] private string animatorState;

		private void Start() => animator.Play(animatorState);
	}

.. image:: ../../Media/AnimatorStateDropdown01.gif

.. note:: 
	The attribute will get the ``Animator`` component from the attached **GameObject** if an animator field name is not specified.
