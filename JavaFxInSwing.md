# Добавить JavaFX в Swing JPane
Во фрагменте ниже представлен пример того, как создать и добавить `Scene` JavaFX в имеющийся объект `JPanel`.
```java
public void accept(JPanel jPanel) {
    final JFXPanel fxPanel = new JFXPanel();
    jPanel.add(fxPanel);
    Platform.runLater(() -> {
        try {
            initFX(fxPanel);
        } catch (IOException e) {
            e.printStackTrace();
        }
    });
}

private void initFX(JFXPanel fxPanel) throws IOException {
    Scene scene = createScene();
    fxPanel.setScene(scene);
}

private Scene createScene() throws IOException {
    Parent root = FXMLLoader.load(getClass().getResource("/simple_inject/javafx_view.fxml"));
    return new  Scene(root, Color.ALICEBLUE);
}
```
Полностью код доступен по ссылкам:
* [Представление в FXML](https://github.com/aleksei-khitev/knowledge_base/blob/master/javafx/src/main/resources/simple_inject/javafx_view.fxml)
* [Контроллер JavaFX](https://github.com/aleksei-khitev/knowledge_base/blob/master/javafx/src/main/java/ru/akhitev/kb/javafx/swing/simple_inject/controller/MainController.java)
* [Приложение на Swing, в которое внедряется JavaFX](https://github.com/aleksei-khitev/knowledge_base/blob/master/javafx/src/main/java/ru/akhitev/kb/javafx/swing/SwingApplication.java)
* [Consumer, который инициализирует и внедряет JavaFX в приложение на Swing](https://github.com/aleksei-khitev/knowledge_base/blob/master/javafx/src/main/java/ru/akhitev/kb/javafx/swing/simple_inject/JavaFxInSwingExample.java)
* [Launcher](https://github.com/aleksei-khitev/knowledge_base/blob/master/javafx/src/main/java/ru/akhitev/kb/javafx/swing/simple_inject/Launcher.java)