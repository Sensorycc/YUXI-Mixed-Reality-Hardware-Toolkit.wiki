`using System.Collections;`
`using System.Collections.Generic;`
`using UnityEngine;`

`public class CapsuleInteractions : MonoBehaviour {`

	`public Renderer rend; `
	`public float speed = 10.0f;`
	`public Color altColor = Color.red;`


	`// Use this for initialization`
	`void Start () {`
		`rend = GetComponent<Renderer>();`
	`}`
	
	`// Update is called once per frame`
	`void Update () {`
		`if (Input.GetKeyDown ("s")) {`
			`toggleCapsule();`
		`}`

		`// change rotation`
		`transform.Rotate(Vector3.left, speed * Time.deltaTime);	`

		`// change the color of the object`
		`if (Input.GetKeyDown (KeyCode.R)){`
			`altColor.r -= 0.1f;`
			`rend.material.color = altColor;`
		`}`
		`if (Input.GetKeyDown (KeyCode.G)){`
			`altColor.g += 0.1f;`
			`rend.material.color = altColor;`
		`}`
	`}`

	`public void toggleCapsule() {`
		`rend.enabled = !rend.enabled;`
	`}`
`}`
