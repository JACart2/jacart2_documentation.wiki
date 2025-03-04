# Message Types

## VehicleState

- Frontend: `vehicle_state`
- Backend: `vehicle_state`

**Uses:**
- Sending/receiving information about the vehicle's current state

**Format:**
```ts
{
	is_navigating: boolean,
	reached_destination: boolean,
	stopped: boolean
}
```


## PointStamped

<small>Frontend: `clicked_point`</small>
<small>Backend: `clicked_point`</small>

**Uses:**
- Defining a destination for navigation

**Format:**
```js
{
	header: Header,
	
	point: {
		x: number,
		y: number,
		z: number
	}
}
```

## PoseWithCovarianceStamped

- Frontend: `limited_pose`
- Backend: `pcl_pose`

**Uses:**
- Sending/receiving cart position/orientation

**Format:**
```js
{
	header: Header,
	pose: Pose
}
```

**Interfaces:**
- [Header](#header)
- [Pose](#pose)

## MarkerArray

- Frontend: `visual_path`
- Backend: `visual_path`

**Uses:**
- Specifying the cart's navigation path

**Format:**
```js
[
	Marker {
		header: Header,
		ns: string,
		id: number,
		type: number,
		action: number,
		pose: Pose,
		scale: Vector3,
		color: ColorRGBA,
		lifetime: { secs: number, nsecs: number },
		frame_locked?: boolean,
		points?: Vector3[],
		colors?: ColorRGBA[],
		text?: string,
		mesh_resource?: string,
		mesh_use_embedded_materials?: boolean
	}
]
```

**Interfaces:**
- [Header](#header)
- [Pose](#pose)
- [ColorRGBA](#colorrgba)

# Interfaces

## Header

Appended to all ROS messages.

```js
{
	seq: number,
	stamp: { 
		secs: number, 
		nsecs: number 
	},
	frame_id: string
}
```

## Vector3

A point in 3D space.

```js
{
	x: number,
	y: number,
	z: number
}
```

## Pose

A Vector3 and Quaternion to represent position and rotation.

```js
{
	position: Vector3 {
		x: number,
		y: number,
		z: number
	},
	orientation: Quaternion {
		x: number,
		y: number,
		z: number,
		w: number
	}
}
```

## ColorRGBA

A color with red, green, blue, and alpha values.

```js
{
	r: number,
	g: number,
	b: number,
	a: number
}
```