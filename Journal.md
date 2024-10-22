# 10.09.2024
Heute habe ich richtig mit GitHub losgelegt und intensiv daran gearbeitet, mein Wissen über React aufzufrischen. Die Arbeit verlief nicht ganz reibungslos – ich hatte einige Probleme mit IntelliJ, die mich ein wenig ausgebremst haben. Zum Glück konnte ich die Schwierigkeiten überwinden und die Aufgaben, die ich mir vorgenommen hatte, erfolgreich abschließen. Es fühlt sich gut an, wieder in den Flow zu kommen.

# 17.09.2024
Das Feedback zur Planung ist heute eingetroffen, und ich habe die Zeit damit verbracht, die Pläne entsprechend anzupassen. Es war ein bisschen Feinarbeit nötig, um sicherzustellen, dass alles mit den Anmerkungen übereinstimmt. Ich habe vor allem mit To-Do-Listen gearbeitet, um den Überblick zu behalten, und mich bemüht, die Planung visuell ansprechender zu gestalten. Ein kleiner, aber wichtiger Schritt, um Ordnung in die Projekte zu bringen.

# 24.09.2024
Heute stand das Backend im Fokus. Wir haben gelernt, wie man ein grundlegendes Backend aufbaut, und ich habe einige Übungen dazu gemacht, um das Gelernte besser zu verstehen. Diese Übungen werden später für die eigene Webseite nützlich sein, da ich das Backend dort einbauen möchte. Außerdem habe ich direkt an meiner Webseite weitergearbeitet, mehr als ursprünglich geplant. Es ist spannend zu sehen, wie die Theorie in die Praxis umgesetzt wird.

# 22.10.2024
Ich habe die Planung erneut überarbeitet und ein wenig optimiert. Parallel dazu ging die Arbeit am Backend weiter. Um sicherzugehen, dass ich nichts vergesse, habe ich mein Wissen dazu noch einmal aufgefrischt und weitere Aufgaben erledigt. Das Backend wird immer robuster, besonders da ich eine einfache API aufgesetzt habe, die CRUD-Operationen für Aufgaben ermöglicht. Das Projekt enthält jetzt grundlegende Funktionalitäten für die Verwaltung von Aufgaben, inklusive Methoden zum Hinzufügen, Bearbeiten, Löschen und Abrufen von Aufgaben

Ein Teil des Backend Codes:

package ch.bbw.tasks;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;

@RestController
@CrossOrigin(origins = "http://localhost:3000")
public class TaskRestController {
    private final TaskRepositoryMock taskRepository;

    @Autowired
    public TaskRestController(TaskRepositoryMock taskRepository) {
        this.taskRepository = taskRepository;
    }

    @GetMapping("/tasks")
    public ResponseEntity<List<Task>> getTasks() {
        return ResponseEntity.status(HttpStatus.OK).contentType(MediaType.APPLICATION_JSON).body(taskRepository.getTasks());
    }

    @GetMapping("/tasks/{id}")
    public ResponseEntity<Task> getTask(@PathVariable int id){
        Optional<Task> task = taskRepository.getTask(id);
        if(task.isPresent())
            return ResponseEntity.status(HttpStatus.OK).contentType(MediaType.APPLICATION_JSON).body(task.get());
        else
            return ResponseEntity.status(HttpStatus.NOT_FOUND).contentType(MediaType.APPLICATION_JSON).body(null);
    }

    @PostMapping("/tasks")
    public ResponseEntity<Task> addTask(@RequestBody Task task) {
        taskRepository.addTask(task);
        return ResponseEntity.status(HttpStatus.CREATED).contentType(MediaType.APPLICATION_JSON).body(task);
    }

    @PutMapping("/tasks/{id}")
    public ResponseEntity<Task> updateTask(@RequestBody Task task, @PathVariable int id) {
        Optional<Task> existingTask = taskRepository.getTask(id);
        if (existingTask.isPresent()) {
            Task updatedTask = existingTask.get();
            updatedTask.setDescription(task.getDescription());
            updatedTask.setCompleted(task.isCompleted());
            return ResponseEntity.status(HttpStatus.OK).contentType(MediaType.APPLICATION_JSON).body(updatedTask);
        } else {
            return ResponseEntity.status(HttpStatus.NOT_FOUND).contentType(MediaType.APPLICATION_JSON).body(null);
        }
    }

    @PatchMapping("/tasks/{id}")
    public ResponseEntity<Task> patchTask(@RequestBody Task task, @PathVariable int id) {
        Optional<Task> existingTask = taskRepository.getTask(id);
        if (existingTask.isPresent()) {
            Task updatedTask = existingTask.get();
            if (task.getDescription() != null) {
                updatedTask.setDescription(task.getDescription());
            }
            if (task.isCompleted() != updatedTask.isCompleted()) {
                updatedTask.setCompleted(task.isCompleted());
            }
            return ResponseEntity.status(HttpStatus.OK).contentType(MediaType.APPLICATION_JSON).body(updatedTask);
        } else {
            return ResponseEntity.status(HttpStatus.NOT_FOUND).contentType(MediaType.APPLICATION_JSON).body(null);
        }
    }

    @DeleteMapping("/tasks/{id}")
    public ResponseEntity<Void> deleteTask(@PathVariable int id) {
        taskRepository.deleteTask(id);
        return ResponseEntity.status(HttpStatus.NO_CONTENT).contentType(MediaType.APPLICATION_JSON).body(null);
    }

    @DeleteMapping("/tasks")
    public ResponseEntity<Void> deleteAllTasks() {
        taskRepository.getTasks().clear();
        return ResponseEntity.status(HttpStatus.NO_CONTENT).contentType(MediaType.APPLICATION_JSON).body(null);
    }
}
Die Entwicklung des RestControllers sorgt dafür, dass die Daten korrekt von der API verarbeitet werden. Besonders hilfreich war es, verschiedene HTTP-Methoden zu implementieren, wie GET, POST, PUT, PATCH und DELETE, um unterschiedliche Aktionen auszuführen. Das steigert nicht nur die Flexibilität, sondern auch meine Erfahrung im Umgang mit Spring Boot.

Es ist ein gutes Gefühl, konkrete Fortschritte zu sehen, besonders weil ich mir das Wissen zu Backend-Entwicklung in letzter Zeit intensiv erarbeitet habe. Ich bin gespannt, wie die nächsten Schritte aussehen und wie das Projekt weiter wächst.