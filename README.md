using UnityEngine;

public class PipeMoveScript : MonoBehaviour
{
    public float moveSpeed = 5f;

    void Update()
    {
        transform.position += Vector3.left * moveSpeed * Time.deltaTime;
    }
}












using UnityEngine;

public class PipeSpawnerScript : MonoBehaviour
{
    public GameObject pipe;
    public float spawnRate = 2f;
    public float heightOffset = 3f;

    private float timer = 0f;

    void Update()
    {
        if (timer < spawnRate)
        {
            timer += Time.deltaTime;
        }
        else
        {
            SpawnPipe();
            timer = 0f;
        }
    }

    void SpawnPipe()
{
    float lowestPoint = transform.position.y - heightOffset;
    float highestPoint = transform.position.y + heightOffset;

    float randomHeight = Random.Range(lowestPoint, highestPoint);

    GameObject newPipe = Instantiate(
        pipe,
        new Vector3(transform.position.x, randomHeight, 0),
        transform.rotation
    );

    Destroy(newPipe, 10f); // zerstört Pipe nach 10 Sekunden
}

}









using UnityEngine;
using UnityEngine.SceneManagement;

public class agathaguyscript : MonoBehaviour
{
    public Rigidbody2D myRigidbody;
    public float jumpForce = 10f;

    public GameObject gameOverUI; // UI Panel

    private bool isDead = false;

    void Start()
    {
        myRigidbody = GetComponent<Rigidbody2D>();
        Time.timeScale = 1f;
    }

    void Update()
    {
        if (!isDead && Input.GetKeyDown(KeyCode.Space))
        {
         myRigidbody.linearVelocity = Vector2.up * jumpForce;

        }
    }

   void OnCollisionEnter2D(Collision2D collision)
{
    Debug.Log("Getroffen: " + collision.gameObject.name);
    Debug.Log("Tag: " + collision.gameObject.tag);

    Die();
}


    void Die()
    {
        isDead = true;
        Time.timeScale = 0f;      // Spiel stoppen
        gameOverUI.SetActive(true);
    }

    public void RestartGame()
    {
        Time.timeScale = 1f;
        SceneManager.LoadScene(SceneManager.GetActiveScene().name);
    }
}
