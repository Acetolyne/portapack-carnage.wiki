## struct ui::Widget::flags_t

bool dirty : 1;			// Widget content has changed.
bool hidden : 1;		// Hide widget and children.
bool focusable : 1;		// Widget can receive focus.
bool highlighted : 1;	        // Show in a highlighted style.
bool visible : 1;		// Object was visible during last paint.