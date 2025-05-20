# Keeping lifecycle methods simple

The `onCreate()` method should never have any logic in it unless strictly unavoidable. Good programming practice dictates that modularisation should be a priority. All logic should be abstracted to their own methods, and then called from the lifecycle methods. In the case of initially setting up the activity and view bindings, the following is a template that always ensures separation of duties.

```kt

class LoginActivity 
    : AppCompatActivity() {

    private lateinit var binding: ActivityLoginBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setupBindings()
        setupLayoutUi() // <-- These must be called in this order before everything else

        // <-- Initialise lateinit dependencies such as services here
        // <-- Call any methods to set up listeners
    }


    private fun setupBindings() {
        binding = ActivityLoginBinding.inflate(layoutInflater)
    }

    private fun setupLayoutUi() {
        enableEdgeToEdge()
        setContentView(binding.root)

        // <-- Add anything to do with configuring UI
    }
}

```

---

# Creating a clean and simple view click-listener


```kt

class LoginActivity 
    : AppCompatActivity(), View.OnClickListener { // <-- Add the inheritance

    private lateinit var binding: ActivityLoginBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setupBindings()
        setupLayoutUi()

        // <-- Initialise lateinit dependencies such as services here
        
        setupOnClickListeners() // <-- Set everything up so that this happens automatically
    }

    override fun onClick(view: View?) { // This method is called automatically
        when (view?.id) {
            binding.exampleButtonInUi.id -> {
                // <-- Don't put the logic here unless it is one-line (clutter free)
                //     Call the method that contains the necessary logic when the element is clicked
            }
        }
    }

    private fun setupOnClickListeners() {
        with(binding) {
            exampleButtonInUi.setOnClickListener(this)

            // <-- You need to manually register each element in the view, but this is still much easier
            //     Than creating and initialising variables for each one (half the code)
        }
    }
}

```

---

# Catching text input updates cleanly

```kt

fun EditText.onTextChanged(afterTextChanged: (String) -> Unit) {
    this.addTextChangedListener(object : TextWatcher {

        override fun beforeTextChanged(
            s: CharSequence?, start: Int, count: Int, after: Int
        ) {
        }

        override fun onTextChanged(
            s: CharSequence?, start: Int, before: Int, count: Int
        ) {
        }

        /**
         * Called after the text has been changed.
         * This is the only important override.
         */
        override fun afterTextChanged(editable: android.text.Editable?) {
            afterTextChanged.invoke(editable.toString())
        }
    })
}

```