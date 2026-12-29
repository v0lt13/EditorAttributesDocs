DataTable Attribute
===================

Attribute to draw the members of a serialized struct or class in a table instead of a dropdown.

This adds the ability for collumns to be resized, reordered or hidden::

	using System;
	using UnityEngine;
	using EditorAttributes;
	
	public class AttributesExample : MonoBehaviour
	{
		[Serializable]
		private struct Data
		{
			public int intField;
			public float floatField;
			public string stringField;
			public bool boolField;
		}
	
		[SerializeField, DataTable] private Data structField;
		[SerializeField, DataTable] private Data[] structArray;
	}

.. image:: ../../Media/DataTable01.png
