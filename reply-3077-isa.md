Right, and it was mine. `is_a?` is a method, so an app answers it as it likes and a `BasicObject` does not have one; Rails asks neither, because `ActiveRecord::Core` declares the predicates. For `def is_a?(k) = true` beside `def empty? = true`, 8.1.4 answers `blank? == true` and this arm answered `false`.

Both files now ask the class, as the `case` arms above them do: `::ActiveRecord::Base === value`. A value that lies is back on the generic arm, where it was before #3077. Fixed in #NEW, with that value in the `object_blank` matrix and the three runtime forms read against Rails' own answers.
