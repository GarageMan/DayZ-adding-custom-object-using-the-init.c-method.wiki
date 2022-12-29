My source of knowledge: https://www.youtube.com/watch?v=EKiq-ZJLGFI

1. Design a custom location using the DayZ Editor
2. Save the file as an c-file (like "filename.c")

	The content will look like:
   
```c
	static void Place_My_New_Objects()
	{
		SpawnObject("whateverobject_01", "x_pos y_pos z_pos", "rot yar we");
		SpawnObject("whateverobject_02", "x_pos y_pos z_pos", "rot yar we");
		...
	}
```

3. Copy/paste that c-file to your server into mpmissions/dayOffline.chernarusplus/CustomLocations
   
	The folder CustomObjects does not exist by default - it is a custom folder, which you can put wherever you like
	and you can name it whatever you want.
	You just have to refer to it in the #include line ;-)

4. Create a c-file "SpawnObject.c" in the folder CustomLocations:

```c
	//Spawner function
	void SpawnObject( string type, vector position, vector orientation )
	{
		auto obj = GetGame().CreateObject( type, position );
		obj.SetPosition( position );
		obj.SetOrientation( orientation );
		obj.SetOrientation( obj.GetOrientation() );	//Collision fix
		obj.Update();
		obj.SetAffectPathgraph( true, false );
		if( obj.CaAffectPathgraph() ) GetGame().GetCallQueue(CALL_CATEGORY_SYSTEM ).CallLater( GetGame().UpdatePathgraphRegionsByObject, 100, false, obj );
	}
```	
5. Edit the file init.c by adding an #include command at the very top to load the SpawnObject-function:
```c
	#include "$CurrentDir:\\mpmissions\\dayzOffline.chernarusplus\\CustomLocations\\SpawnObject.c";
```	
	**This has only to be done once - it will load the function SpawnObject()**

6. Back to your custom location file you just created with DayZ Editor:
	
	Add the following line as the second one:
```c	
	#include "$CurrentDir:\\mpmissions\\dayzOffline.chernarusplus\\CustomLocations\\filename.c";
```
7. Add additional lines, one for each custom location you created (see 1.)

8. Add the folliwing line to the file init.c at the ending of the void main()
```c
	void main ()
	{
		...
		...
		...
		Place_My_New_Objects();		// This will call the function loaded via the #include command(s)
	}
```
