DisableInPlayMode Attribute
===========================

Attribute to disable a field when entering play mode.

Example::

	using UnityEngine;
	using EditorAttributes;
	
	public class AttributesExample : MonoBehaviour
	{
		[SerializeField, DisableInPlayMode] private int field;
	}

.. image:: ../../Media/DisableInPlayMode01.gif

Useful when you want to make sure no values can be modified in the inspector while you're playing the game but you can still see them.
