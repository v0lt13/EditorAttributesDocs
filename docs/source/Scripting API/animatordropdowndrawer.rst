AnimatorDropdownDrawer
======================

Base class used to implement dropdowns for the animator.

**Inheritance:**
	- *object* -> *GUIDrawer* -> *PropertyDrawer* -> *PropertyDrawerBase* -> *CollectionDisplayDrawer* -> *AnimatorDropdownDrawer*

**Namespace:** 
	*EditorAttributes.Editor*
	
**Assembly:**
	*EditorAttributes.Editor.asmdef*
	
Syntax::

	public abstract class AnimatorDropdownDrawer : CollectionDisplayDrawer

Fields
------

animatorHashToName
^^^^^^^^^^^^^^^^^^

A map representing the pair of an animator string and hash.

**Type:** ``Dictionary<int, string>``

Declaration::

	protected readonly Dictionary<int, string> animatorHashToName;

Properties
----------

AnimatorFieldName
^^^^^^^^^^^^^^^^^

Use this to initalize the animator field name from the attribute.

**Type:** ``string``

Declaration::

	protected abstract string AnimatorFieldName { get; }

Methods
-------

GetChoices(AnimatorController)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Creates a list of choices for the animator dropdown.

Declaration::

	protected abstract List<string> GetChoices(AnimatorController controller)
	
**Parameters:**
	- ``AnimatorController`` controller: Reference to the animator controller asset

**Returns:** ``List<string>``: The choices for the dropdown