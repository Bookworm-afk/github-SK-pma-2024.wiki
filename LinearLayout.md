LinearLayout je kontejner, který řadí své podřazené prvky do jednoho směru (vertikálně nebo horizontálně). Používá se v klasických rozvrženích UI pomocí XML.

Důležité informace:

Každý podřazený prvek je zarovnán podle předchozího prvku.
Rozvržení může být vertikální nebo horizontální.

<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello, World!" />

    <Button
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Click me!" />
</LinearLayout>
