HideInPlayMode Attribute
========================

Attribute to hide a field when entering play mode.

Example::
	
	using UnityEngine;
	using EditorAttributes;
	
	public class AttributesExample : MonoBehaviour
	{
		[SerializeField, HideInPlayMode] private int field;
	}

.. image:: ../../Media/HideInPlayMode01.gif
