# Core Attributes

## Character Movement

Character movement is based on modifying the values of the Unity Character Controller, allowing smooth and more directional movement. Rather than using a Rigidbody.Addforce, we call the movement based on the character controller then multiply it by a speed value. For smooth realtime movement, instead of calling our functions using the Update() method, we use FixedUpdate() so eveything is called per frame. 