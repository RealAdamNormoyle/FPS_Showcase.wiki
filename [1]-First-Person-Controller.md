This is a fairly simple character controller, able to work independently to any other system.

`
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Animations;

public class FirstPersonController : MonoBehaviour
{
    [SerializeField] bool advancedController = false;
    [SerializeField] RotationConstraint cameraXRotation = default;
    [SerializeField] Camera mainCamera = default;
    [SerializeField] float walkingFov = 0f;
    [SerializeField] float runningFov = 0f;
    [SerializeField] float walkingSpeed = 0f;
    [SerializeField] float runningSpeed = 0f;
    [SerializeField] float crouchingSpeed = 0f;
    [SerializeField] float cameraXSensitivity = 0f;
    [SerializeField] float cameraYSensitivity = 0f;

    [SerializeField] float cameraHeightStand = 1f;
    [SerializeField] float cameraHeightCrouch = 0.5f;

    [SerializeField] float jumpForce = 10f;

    [SerializeField] KeyCode forward;
    [SerializeField] KeyCode backward;
    [SerializeField] KeyCode left;
    [SerializeField] KeyCode right;
    [SerializeField] KeyCode run;
    [SerializeField] KeyCode crouch;
    [SerializeField] KeyCode jump;

    [SerializeField] LayerMask groundLayer;

    PlayerMovementState movementMode;
    Vector3 movementDirection;
    Rigidbody rbody;
    RaycastHit[] raycastHit;
    bool isGrounded;
    GameObject detectedObject;
    GameObject interactingObject;
    float objectDistance = 0f;

    // Start is called before the first frame update
    void Awake()
    {
        Initialize();
    }

    void Initialize()
    {
        cameraXRotation.weight = 0.5f;
        movementMode = PlayerMovementState.Walking;
        rbody = GetComponent<Rigidbody>();
    }

    // Update is called once per frame
    void Update()
    {
        if (InventorySystem.Instance.isActive)
            return;

        GetInput();
        GroundCheck();
        Movement();
        ObjectChecking();
    }

    void GetInput()
    {

        //Movement Direction input
        movementDirection = Vector3.zero;
        if (Input.GetKey(forward))
            movementDirection.z = 1;
        else if (Input.GetKey(backward))
            movementDirection.z = -1;

        if (Input.GetKey(left))
            movementDirection.x = -0.5f;
        else if (Input.GetKey(right))
            movementDirection.x = 0.5f;

        //Movement Modes, Walking,Running,Crouching
        if (Input.GetKey(run) && movementDirection.z > 0 && isGrounded)
            SetMovementMode(PlayerMovementState.Running);
        else if (Input.GetKey(crouch) && isGrounded)
            SetMovementMode(PlayerMovementState.Crouching);
        else if (Input.GetKey(jump) && movementMode != PlayerMovementState.Jumping)
            Jump();
        else if (isGrounded)
            SetMovementMode(PlayerMovementState.Walking);

        //Camera Movement
        cameraXRotation.weight = Mathf.Clamp(cameraXRotation.weight + (Input.GetAxis("Mouse Y") / 100) * (cameraYSensitivity * 2) * Time.deltaTime, 0f, 1f);
        transform.Rotate(0, Input.GetAxis("Mouse X") * (cameraXSensitivity * 2) * Time.deltaTime, 0);
        mainCamera.transform.parent.transform.localPosition = Vector3.Lerp(mainCamera.transform.parent.transform.localPosition, ((movementMode == PlayerMovementState.Crouching) ? new Vector3(0, cameraHeightCrouch, 0) : new Vector3(0, cameraHeightStand, 0)), 4 * Time.deltaTime);

        if (Input.GetMouseButtonDown(0) && detectedObject != null)
            GrabObject();
        else if (Input.GetMouseButtonUp(0) && interactingObject != null)
            DropObject();
    }

    void Jump()
    {
        SetMovementMode(PlayerMovementState.Jumping);
        rbody.AddForce(Vector3.up * jumpForce, ForceMode.Impulse);
    }

    void GroundCheck()
    {

        raycastHit = Physics.RaycastAll(transform.position, Vector3.down, 1.1f, groundLayer, QueryTriggerInteraction.Ignore);

        if (raycastHit.Length > 0)
        {
            if (!isGrounded)
            {
                SetMovementMode(PlayerMovementState.Walking);
            }
            isGrounded = true;

        }
        else
        {
            isGrounded = false;
        }

    }

    void SetMovementMode(PlayerMovementState mode)
    {
        if (movementMode != mode)
        {
            //play Animation

        }

        movementMode = mode;
    }

    void Movement()
    {
        float speed = 0f;
        float fov = mainCamera.fieldOfView;
        switch (movementMode)
        {
            case PlayerMovementState.Crouching:
                speed = crouchingSpeed;
                fov = walkingFov;
                break;
            case PlayerMovementState.Walking:
                speed = walkingSpeed;
                fov = walkingFov;
                break;
            case PlayerMovementState.Running:
                fov = runningFov;
                speed = runningSpeed;
                break;
        }

        transform.position += transform.TransformDirection(movementDirection * speed * Time.deltaTime);

        if (Mathf.Abs(mainCamera.fieldOfView - fov) > 0.1f)
            fov = Mathf.Lerp(mainCamera.fieldOfView, fov, 4 * Time.deltaTime);


        mainCamera.fieldOfView = fov;
    }

    void ObjectChecking()
    {
        detectedObject = null;

        if (interactingObject == null)
        {
            var hit = Physics.RaycastAll(mainCamera.transform.position, mainCamera.transform.forward, 5);

            if (hit.Length > 0 && hit[0].collider.CompareTag("Object"))
            {
                detectedObject = hit[0].collider.gameObject;
                objectDistance = Vector3.Distance(hit[0].point , transform.position);
            }

        }
        else
        {
            interactingObject.transform.position = mainCamera.transform.position + (mainCamera.transform.forward * objectDistance);
        }
    }

    void GrabObject()
    {
        interactingObject = detectedObject;
        interactingObject.GetComponent<Rigidbody>().isKinematic = true;
        detectedObject = null;

    }

    void DropObject()
    {
        interactingObject.GetComponent<Rigidbody>().isKinematic = false;
        interactingObject = null;
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Item"))
        {
            InventorySystem.Instance.AddLootItemInRange(other.GetComponent<Item>());
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.CompareTag("Item"))
        {
            InventorySystem.Instance.RemoveLootItemFromRange(other.GetComponent<Item>());
        }
    }

}

public enum PlayerMovementState
{
    Walking,
    Running,
    Crouching,
    Jumping
}

`