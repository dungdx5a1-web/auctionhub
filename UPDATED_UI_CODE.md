# AuctionHub UI update code

Các file dưới đây là toàn bộ phần FXML/CSS đã được chỉnh lại. Controller, model, service, dao, network không bị sửa.

## src/main/resources/client/fxml/LoginView.fxml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.geometry.Insets?>
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.CheckBox?>
<?import javafx.scene.control.Hyperlink?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.PasswordField?>
<?import javafx.scene.control.ProgressIndicator?>
<?import javafx.scene.control.TextField?>
<?import javafx.scene.layout.HBox?>
<?import javafx.scene.layout.Pane?>
<?import javafx.scene.layout.Priority?>
<?import javafx.scene.layout.Region?>
<?import javafx.scene.layout.StackPane?>
<?import javafx.scene.layout.VBox?>

<StackPane xmlns="http://javafx.com/javafx/21" xmlns:fx="http://javafx.com/fxml/1"
           fx:controller="com.auctionhub.client.controller.LoginController"
           styleClass="app-root auth-root">
    <children>
        <HBox maxWidth="Infinity" maxHeight="Infinity" styleClass="auth-shell">
            <children>
                <StackPane prefWidth="548" minWidth="500" HBox.hgrow="SOMETIMES" styleClass="auth-hero">
                    <children>
                        <Region prefWidth="820" prefHeight="34" rotate="-7" translateY="-60" styleClass="hero-glow hero-glow-one"/>
                        <Region prefWidth="760" prefHeight="28" rotate="-20" translateY="170" styleClass="hero-glow hero-glow-two"/>
                        <VBox alignment="TOP_LEFT" spacing="18" StackPane.alignment="TOP_LEFT">
                            <padding>
                                <Insets top="76" right="34" bottom="34" left="34"/>
                            </padding>
                            <Label text="AUCTIONHUB" styleClass="hero-brand" wrapText="true"/>
                            <Label text="Online Auction Platform" styleClass="hero-subtitle"/>
                        </VBox>
                    </children>
                </StackPane>

                <VBox spacing="0" alignment="TOP_CENTER" HBox.hgrow="ALWAYS" styleClass="auth-content">
                    <children>
                        <HBox alignment="CENTER_RIGHT" spacing="56" styleClass="auth-nav">
                            <padding>
                                <Insets top="50" right="66" bottom="22" left="66"/>
                            </padding>
                            <Label text="⌂ Home" styleClass="auth-nav-link active"/>
                            <Label text="About us" styleClass="auth-nav-link"/>
                            <Label text="Contact" styleClass="auth-nav-link"/>
                            <Label text="Log in" styleClass="auth-login-pill"/>
                        </HBox>

                        <Pane VBox.vgrow="ALWAYS" minHeight="52"/>

                        <VBox alignment="CENTER" spacing="18" maxWidth="520" styleClass="auth-form-card">
                            <children>
                                <Label text="LOG IN" styleClass="auth-title"/>

                                <VBox spacing="18" maxWidth="500">
                                    <children>
                                        <HBox alignment="CENTER_LEFT" spacing="14" styleClass="input-shell">
                                            <Label text="♟" styleClass="input-icon"/>
                                            <TextField fx:id="usernameField" promptText="Tên đăng nhập" HBox.hgrow="ALWAYS" styleClass="input-inside"/>
                                        </HBox>

                                        <HBox alignment="CENTER_LEFT" spacing="14" styleClass="input-shell">
                                            <Label text="▣" styleClass="input-icon"/>
                                            <PasswordField fx:id="passwordField" promptText="Mật khẩu" HBox.hgrow="ALWAYS" styleClass="input-inside"/>
                                        </HBox>
                                    </children>
                                </VBox>

                                <HBox alignment="CENTER" spacing="170" maxWidth="500" styleClass="auth-extra-row">
                                    <children>
                                        <CheckBox text="Nhớ tài khoản" styleClass="remember-check"/>
                                        <Hyperlink text="Quên mật khẩu?" styleClass="flat-link"/>
                                    </children>
                                </HBox>

                                <Button text="Log in" onAction="#handleLogin" minWidth="220" prefHeight="58" styleClass="login-submit-button"/>

                                <HBox alignment="CENTER" spacing="6">
                                    <children>
                                        <Label text="or" styleClass="auth-muted"/>
                                        <Hyperlink text="Register" onAction="#openRegister" styleClass="register-link"/>
                                    </children>
                                </HBox>

                                <HBox alignment="CENTER" spacing="10" maxWidth="500" styleClass="auth-status-row">
                                    <children>
                                        <ProgressIndicator fx:id="loadingIndicator" prefWidth="24" prefHeight="24" visible="false"/>
                                        <Label fx:id="statusLabel"
                                               text="Nhập tài khoản mẫu hoặc tài khoản tự tạo để bắt đầu."
                                               wrapText="true" styleClass="form-note"/>
                                    </children>
                                </HBox>

                                <Label text="Demo: admin/admin123 • seller1/seller123 • bidder1/bidder123"
                                       wrapText="true" styleClass="hint demo-hint"/>
                            </children>
                        </VBox>

                        <Pane VBox.vgrow="ALWAYS" minHeight="70"/>
                    </children>
                </VBox>
            </children>
        </HBox>
    </children>
</StackPane>

```

## src/main/resources/client/fxml/RegisterView.fxml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.geometry.Insets?>
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.ComboBox?>
<?import javafx.scene.control.Hyperlink?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.PasswordField?>
<?import javafx.scene.control.ProgressIndicator?>
<?import javafx.scene.control.TextField?>
<?import javafx.scene.layout.HBox?>
<?import javafx.scene.layout.Pane?>
<?import javafx.scene.layout.Priority?>
<?import javafx.scene.layout.Region?>
<?import javafx.scene.layout.StackPane?>
<?import javafx.scene.layout.VBox?>

<StackPane xmlns="http://javafx.com/javafx/21" xmlns:fx="http://javafx.com/fxml/1"
           fx:controller="com.auctionhub.client.controller.RegisterController"
           styleClass="app-root auth-root">
    <children>
        <HBox maxWidth="Infinity" maxHeight="Infinity" styleClass="auth-shell">
            <children>
                <StackPane prefWidth="500" minWidth="460" HBox.hgrow="SOMETIMES" styleClass="auth-hero">
                    <children>
                        <Region prefWidth="820" prefHeight="34" rotate="-7" translateY="-60" styleClass="hero-glow hero-glow-one"/>
                        <Region prefWidth="760" prefHeight="28" rotate="-20" translateY="170" styleClass="hero-glow hero-glow-two"/>
                        <VBox alignment="TOP_LEFT" spacing="18" StackPane.alignment="TOP_LEFT">
                            <padding>
                                <Insets top="76" right="34" bottom="34" left="34"/>
                            </padding>
                            <Label text="AUCTIONHUB" styleClass="hero-brand" wrapText="true"/>
                            <Label text="Create your auction account" styleClass="hero-subtitle"/>
                        </VBox>
                    </children>
                </StackPane>

                <VBox alignment="TOP_CENTER" spacing="0" HBox.hgrow="ALWAYS" styleClass="auth-content">
                    <children>
                        <HBox alignment="CENTER_RIGHT" spacing="44" styleClass="auth-nav">
                            <padding>
                                <Insets top="46" right="66" bottom="18" left="66"/>
                            </padding>
                            <Label text="⌂ Home" styleClass="auth-nav-link active"/>
                            <Label text="About us" styleClass="auth-nav-link"/>
                            <Label text="Contact" styleClass="auth-nav-link"/>
                            <Hyperlink text="Log in" onAction="#backToLogin" styleClass="auth-login-link"/>
                        </HBox>

                        <Pane VBox.vgrow="ALWAYS" minHeight="16"/>

                        <VBox alignment="CENTER" spacing="14" maxWidth="520" styleClass="auth-form-card register-card">
                            <children>
                                <Label text="REGISTER" styleClass="auth-title"/>
                                <Label text="Tạo tài khoản để tham gia đặt giá hoặc mở phiên đấu giá mới"
                                       wrapText="true" styleClass="auth-lead"/>

                                <VBox spacing="12" maxWidth="500">
                                    <children>
                                        <HBox alignment="CENTER_LEFT" spacing="14" styleClass="input-shell compact">
                                            <Label text="♟" styleClass="input-icon"/>
                                            <TextField fx:id="usernameField" promptText="Tên đăng nhập" HBox.hgrow="ALWAYS" styleClass="input-inside"/>
                                        </HBox>
                                        <HBox alignment="CENTER_LEFT" spacing="14" styleClass="input-shell compact">
                                            <Label text="☻" styleClass="input-icon"/>
                                            <TextField fx:id="fullNameField" promptText="Họ tên" HBox.hgrow="ALWAYS" styleClass="input-inside"/>
                                        </HBox>
                                        <HBox alignment="CENTER_LEFT" spacing="14" styleClass="input-shell compact">
                                            <Label text="✉" styleClass="input-icon"/>
                                            <TextField fx:id="emailField" promptText="Email" HBox.hgrow="ALWAYS" styleClass="input-inside"/>
                                        </HBox>
                                        <ComboBox fx:id="roleComboBox" promptText="Vai trò" maxWidth="Infinity" styleClass="auth-combo"/>
                                        <HBox alignment="CENTER_LEFT" spacing="14" styleClass="input-shell compact">
                                            <Label text="▣" styleClass="input-icon"/>
                                            <PasswordField fx:id="passwordField" promptText="Mật khẩu" HBox.hgrow="ALWAYS" styleClass="input-inside"/>
                                        </HBox>
                                        <HBox alignment="CENTER_LEFT" spacing="14" styleClass="input-shell compact">
                                            <Label text="▣" styleClass="input-icon"/>
                                            <PasswordField fx:id="confirmPasswordField" promptText="Xác nhận mật khẩu" HBox.hgrow="ALWAYS" styleClass="input-inside"/>
                                        </HBox>
                                    </children>
                                </VBox>

                                <Button text="Đăng ký" onAction="#handleRegister" minWidth="240" prefHeight="52" styleClass="login-submit-button"/>
                                <Hyperlink text="Quay lại đăng nhập" onAction="#backToLogin" styleClass="register-link"/>

                                <HBox alignment="CENTER" spacing="10" maxWidth="500" styleClass="auth-status-row">
                                    <children>
                                        <ProgressIndicator fx:id="loadingIndicator" prefWidth="24" prefHeight="24" visible="false"/>
                                        <Label fx:id="statusLabel" text="Seller có thể tạo phiên đấu giá, Bidder có thể đặt giá."
                                               wrapText="true" styleClass="form-note"/>
                                    </children>
                                </HBox>
                            </children>
                        </VBox>

                        <Pane VBox.vgrow="ALWAYS" minHeight="24"/>
                    </children>
                </VBox>
            </children>
        </HBox>
    </children>
</StackPane>

```

## src/main/resources/client/fxml/ShellView.fxml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.geometry.Insets?>
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.layout.BorderPane?>
<?import javafx.scene.layout.HBox?>
<?import javafx.scene.layout.Pane?>
<?import javafx.scene.layout.Priority?>
<?import javafx.scene.layout.StackPane?>
<?import javafx.scene.layout.VBox?>

<BorderPane xmlns="http://javafx.com/javafx/21" xmlns:fx="http://javafx.com/fxml/1"
            fx:controller="com.auctionhub.client.controller.ShellController"
            styleClass="app-root shell-root">
    <top>
        <HBox alignment="CENTER_LEFT" spacing="18" styleClass="shell-header">
            <padding>
                <Insets top="14" right="26" bottom="14" left="26"/>
            </padding>
            <HBox alignment="CENTER_LEFT" spacing="10">
                <Label text="▰" styleClass="brand-gavel"/>
                <Label text="AuctionHub" styleClass="shell-brand"/>
            </HBox>
            <Pane HBox.hgrow="ALWAYS"/>
            <Label fx:id="currentUserLabel" styleClass="user-chip"/>
            <Label fx:id="roleBadgeLabel" styleClass="role-chip"/>
            <Button text="Log out" onAction="#handleLogout" styleClass="header-logout-button"/>
        </HBox>
    </top>

    <center>
        <HBox spacing="18" styleClass="shell-body">
            <padding>
                <Insets top="20" right="20" bottom="20" left="20"/>
            </padding>
            <VBox spacing="12" prefWidth="236" minWidth="220" styleClass="sidebar">
                <padding>
                    <Insets top="22" right="16" bottom="22" left="16"/>
                </padding>
                <Label text="MENU" styleClass="sidebar-caption"/>
                <Button text="⌂  Phiên đấu giá" onAction="#openAuctionDashboard" maxWidth="Infinity" styleClass="sidebar-button active"/>
                <Button fx:id="sellerDashboardButton" text="▣  Seller Dashboard" onAction="#openSellerDashboard" maxWidth="Infinity" styleClass="sidebar-button"/>
                <Button fx:id="adminDashboardButton" text="▤  Admin Dashboard" onAction="#openAdminDashboard" maxWidth="Infinity" styleClass="sidebar-button"/>
                <Pane VBox.vgrow="ALWAYS"/>
                <VBox spacing="8" styleClass="sidebar-help-card">
                    <Label text="AUNCTION BOT" styleClass="sidebar-help-title"/>
                    <Label text="Trợ lý luôn sẵn sàng hỗ trợ quy trình đấu giá của bạn." wrapText="true" styleClass="sidebar-help-text"/>
                </VBox>
            </VBox>

            <StackPane fx:id="contentHost" HBox.hgrow="ALWAYS" minWidth="650" styleClass="content-host"/>
            <BorderPane fx:id="chatbotHost" prefWidth="330" minWidth="310" maxWidth="360" styleClass="chat-host"/>
        </HBox>
    </center>
</BorderPane>

```

## src/main/resources/client/fxml/AuctionDashboardView.fxml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.geometry.Insets?>
<?import javafx.scene.chart.CategoryAxis?>
<?import javafx.scene.chart.LineChart?>
<?import javafx.scene.chart.NumberAxis?>
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.ComboBox?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.ProgressIndicator?>
<?import javafx.scene.control.ScrollPane?>
<?import javafx.scene.control.SplitPane?>
<?import javafx.scene.control.TableColumn?>
<?import javafx.scene.control.TableView?>
<?import javafx.scene.control.TextArea?>
<?import javafx.scene.control.TextField?>
<?import javafx.scene.layout.BorderPane?>
<?import javafx.scene.layout.GridPane?>
<?import javafx.scene.layout.HBox?>
<?import javafx.scene.layout.Pane?>
<?import javafx.scene.layout.Priority?>
<?import javafx.scene.layout.VBox?>

<BorderPane xmlns="http://javafx.com/javafx/21" xmlns:fx="http://javafx.com/fxml/1"
            fx:controller="com.auctionhub.client.controller.AuctionDashboardController"
            styleClass="dashboard-page auction-page">
    <top>
        <VBox spacing="14" styleClass="page-header">
            <padding>
                <Insets top="26" right="28" bottom="18" left="28"/>
            </padding>
            <HBox alignment="CENTER_LEFT" spacing="16">
                <VBox spacing="4">
                    <Label text="Danh sách các phiên đấu giá" styleClass="page-title"/>
                    <Label text="Tìm kiếm, theo dõi realtime và đặt giá cho phiên đang mở." styleClass="page-subtitle"/>
                </VBox>
                <Pane HBox.hgrow="ALWAYS"/>
                <ProgressIndicator fx:id="loadingIndicator" prefWidth="30" prefHeight="30" visible="false"/>
            </HBox>
            <HBox alignment="CENTER_LEFT" spacing="12" styleClass="filter-bar">
                <TextField fx:id="searchField" promptText="Tìm kiếm theo tên hoặc mô tả" onKeyReleased="#applyFilters"
                           HBox.hgrow="ALWAYS" styleClass="search-field"/>
                <ComboBox fx:id="statusFilterCombo" onAction="#applyFilters" prefWidth="135" styleClass="filter-combo"/>
                <ComboBox fx:id="sortCombo" onAction="#applyFilters" prefWidth="165" styleClass="filter-combo"/>
                <Button text="REFRESH" onAction="#refreshAuctions" styleClass="pill-button"/>
            </HBox>
        </VBox>
    </top>

    <center>
        <SplitPane dividerPositions="0.40" styleClass="clean-split-pane">
            <items>
                <VBox spacing="14" styleClass="auction-list-card">
                    <padding>
                        <Insets top="18" right="18" bottom="18" left="18"/>
                    </padding>
                    <HBox alignment="CENTER_LEFT" spacing="8">
                        <Label text="Các phiên hiện có" styleClass="card-title"/>
                        <Pane HBox.hgrow="ALWAYS"/>
                        <Label text="Live" styleClass="live-chip"/>
                    </HBox>
                    <TableView fx:id="auctionTable" VBox.vgrow="ALWAYS" styleClass="table-view auction-table">
                        <columns>
                            <TableColumn fx:id="titleColumn" text="Tên sản phẩm" prefWidth="190"/>
                            <TableColumn fx:id="typeColumn" text="Loại" prefWidth="105"/>
                            <TableColumn fx:id="currentPriceColumn" text="Giá hiện tại" prefWidth="135"/>
                            <TableColumn fx:id="statusColumn" text="Trạng thái" prefWidth="115"/>
                        </columns>
                    </TableView>
                </VBox>

                <ScrollPane fitToWidth="true" hbarPolicy="NEVER" styleClass="detail-scroll">
                    <content>
                        <VBox spacing="16" styleClass="detail-pane">
                            <padding>
                                <Insets top="18" right="18" bottom="20" left="18"/>
                            </padding>

                            <VBox spacing="8" styleClass="detail-card main-detail-card">
                                <padding>
                                    <Insets top="22" right="22" bottom="22" left="22"/>
                                </padding>
                                <Label text="Thông tin giao dịch" styleClass="detail-heading"/>
                                <Label fx:id="detailTitleLabel" text="Chọn một phiên để xem chi tiết"
                                       wrapText="true" styleClass="detail-title"/>
                                <Label fx:id="detailMetaLabel" text="Meta" wrapText="true" styleClass="detail-meta"/>

                                <GridPane hgap="14" vgap="10" styleClass="info-grid">
                                    <Label text="Seller:" GridPane.rowIndex="0" GridPane.columnIndex="0" styleClass="info-label"/>
                                    <Label fx:id="sellerLabel" text="-" GridPane.rowIndex="0" GridPane.columnIndex="1" styleClass="info-value"/>
                                    <Label text="Leader:" GridPane.rowIndex="1" GridPane.columnIndex="0" styleClass="info-label"/>
                                    <Label fx:id="leaderLabel" text="-" GridPane.rowIndex="1" GridPane.columnIndex="1" styleClass="info-value"/>
                                    <Label text="Status:" GridPane.rowIndex="2" GridPane.columnIndex="0" styleClass="info-label"/>
                                    <Label fx:id="statusLabel" text="-" GridPane.rowIndex="2" GridPane.columnIndex="1" styleClass="status-badge"/>
                                    <Label text="End time:" GridPane.rowIndex="3" GridPane.columnIndex="0" styleClass="info-label"/>
                                    <Label fx:id="timeLabel" text="-" GridPane.rowIndex="3" GridPane.columnIndex="1" styleClass="info-value"/>
                                    <Label text="Winner:" GridPane.rowIndex="4" GridPane.columnIndex="0" styleClass="info-label"/>
                                    <Label fx:id="winnerLabel" text="-" GridPane.rowIndex="4" GridPane.columnIndex="1" styleClass="info-value"/>
                                </GridPane>

                                <TextArea fx:id="descriptionArea" editable="false" prefRowCount="4" wrapText="true" styleClass="description-box"/>

                                <HBox spacing="10" alignment="CENTER_LEFT" styleClass="bid-row">
                                    <TextField fx:id="bidAmountField" promptText="Nhập giá bid" HBox.hgrow="ALWAYS" styleClass="outline-field"/>
                                    <Button fx:id="placeBidButton" text="Đặt giá" onAction="#handlePlaceBid" styleClass="primary-button bid-button"/>
                                </HBox>
                                <HBox spacing="10" alignment="CENTER_LEFT" styleClass="bid-row">
                                    <TextField fx:id="autoMaxBidField" promptText="maxBid" HBox.hgrow="ALWAYS" styleClass="outline-field"/>
                                    <TextField fx:id="autoIncrementField" promptText="increment" HBox.hgrow="ALWAYS" styleClass="outline-field"/>
                                    <Button fx:id="autoBidButton" text="Lưu AutoBid" onAction="#handleAutoBid" styleClass="secondary-red-button"/>
                                </HBox>
                            </VBox>

                            <VBox spacing="12" styleClass="detail-card">
                                <padding>
                                    <Insets top="18" right="18" bottom="18" left="18"/>
                                </padding>
                                <Label text="Bid history" styleClass="section-pill-title"/>
                                <TableView fx:id="bidHistoryTable" prefHeight="185" styleClass="table-view history-table">
                                    <columns>
                                        <TableColumn fx:id="bidTimeColumn" text="Thời gian" prefWidth="160"/>
                                        <TableColumn fx:id="bidderColumn" text="Người bid" prefWidth="120"/>
                                        <TableColumn fx:id="bidAmountColumn" text="Giá" prefWidth="115"/>
                                        <TableColumn fx:id="bidTypeColumn" text="Kiểu" prefWidth="90"/>
                                    </columns>
                                </TableView>
                            </VBox>

                            <VBox spacing="12" styleClass="detail-card">
                                <padding>
                                    <Insets top="18" right="18" bottom="18" left="18"/>
                                </padding>
                                <Label text="Realtime statistics" styleClass="section-pill-title"/>
                                <LineChart fx:id="priceChart" animated="false" createSymbols="true" legendVisible="false" prefHeight="250" styleClass="price-chart">
                                    <xAxis>
                                        <CategoryAxis label="Thời gian"/>
                                    </xAxis>
                                    <yAxis>
                                        <NumberAxis label="Giá cao nhất"/>
                                    </yAxis>
                                </LineChart>
                            </VBox>
                        </VBox>
                    </content>
                </ScrollPane>
            </items>
        </SplitPane>
    </center>
</BorderPane>

```

## src/main/resources/client/fxml/SellerDashboardView.fxml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.geometry.Insets?>
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.ComboBox?>
<?import javafx.scene.control.DatePicker?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.SplitPane?>
<?import javafx.scene.control.TableColumn?>
<?import javafx.scene.control.TableView?>
<?import javafx.scene.control.TextArea?>
<?import javafx.scene.control.TextField?>
<?import javafx.scene.layout.BorderPane?>
<?import javafx.scene.layout.ColumnConstraints?>
<?import javafx.scene.layout.GridPane?>
<?import javafx.scene.layout.HBox?>
<?import javafx.scene.layout.Pane?>
<?import javafx.scene.layout.Priority?>
<?import javafx.scene.layout.VBox?>

<BorderPane xmlns="http://javafx.com/javafx/21" xmlns:fx="http://javafx.com/fxml/1"
            fx:controller="com.auctionhub.client.controller.SellerDashboardController"
            styleClass="dashboard-page seller-page">
    <top>
        <HBox alignment="CENTER_LEFT" spacing="14" styleClass="page-header seller-header">
            <padding>
                <Insets top="26" right="28" bottom="20" left="28"/>
            </padding>
            <VBox spacing="4">
                <Label text="SELLER DASHBOARD" styleClass="page-title"/>
                <Label text="Quản lý sản phẩm, giá khởi điểm và trạng thái các phiên của bạn." styleClass="page-subtitle"/>
            </VBox>
            <Pane HBox.hgrow="ALWAYS"/>
            <Button text="REFRESH" onAction="#loadMyAuctions" styleClass="soft-action-button"/>
            <Button text="CLEAR FORM" onAction="#clearForm" styleClass="soft-action-button"/>
        </HBox>
    </top>

    <center>
        <SplitPane dividerPositions="0.45" styleClass="clean-split-pane">
            <items>
                <VBox spacing="14" styleClass="seller-list-card">
                    <padding>
                        <Insets top="18" right="18" bottom="18" left="18"/>
                    </padding>
                    <HBox alignment="CENTER_LEFT" spacing="8">
                        <Label text="Phiên đấu giá của tôi" styleClass="card-title"/>
                        <Pane HBox.hgrow="ALWAYS"/>
                        <Label text="SELLER" styleClass="live-chip"/>
                    </HBox>
                    <TableView fx:id="sellerAuctionTable" VBox.vgrow="ALWAYS" styleClass="table-view seller-table">
                        <columns>
                            <TableColumn fx:id="sellerTitleColumn" text="Tên phiên" prefWidth="230"/>
                            <TableColumn fx:id="sellerPriceColumn" text="Giá hiện tại" prefWidth="145"/>
                            <TableColumn fx:id="sellerStatusColumn" text="Status" prefWidth="120"/>
                        </columns>
                    </TableView>
                </VBox>

                <VBox spacing="14" styleClass="seller-form-card">
                    <padding>
                        <Insets top="22" right="26" bottom="24" left="26"/>
                    </padding>
                    <HBox alignment="CENTER_LEFT" spacing="10">
                        <Label text="Thông tin phiên đấu giá" styleClass="detail-heading"/>
                        <Pane HBox.hgrow="ALWAYS"/>
                        <Label text="ELECTRONICS" styleClass="section-pill-title"/>
                    </HBox>
                    <GridPane hgap="16" vgap="11" styleClass="seller-form-grid">
                        <columnConstraints>
                            <ColumnConstraints minWidth="120" prefWidth="155"/>
                            <ColumnConstraints hgrow="ALWAYS"/>
                        </columnConstraints>

                        <Label text="Loại item:" GridPane.rowIndex="0" GridPane.columnIndex="0" styleClass="form-label"/>
                        <ComboBox fx:id="itemTypeCombo" maxWidth="Infinity" GridPane.rowIndex="0" GridPane.columnIndex="1" styleClass="form-combo"/>

                        <Label text="Tiêu đề:" GridPane.rowIndex="1" GridPane.columnIndex="0" styleClass="form-label"/>
                        <TextField fx:id="titleField" GridPane.rowIndex="1" GridPane.columnIndex="1" styleClass="outline-field"/>

                        <Label text="Giá khởi điểm:" GridPane.rowIndex="2" GridPane.columnIndex="0" styleClass="form-label"/>
                        <TextField fx:id="startPriceField" GridPane.rowIndex="2" GridPane.columnIndex="1" styleClass="outline-field"/>

                        <Label text="Bước giá tối thiểu:" GridPane.rowIndex="3" GridPane.columnIndex="0" styleClass="form-label"/>
                        <TextField fx:id="minIncrementField" GridPane.rowIndex="3" GridPane.columnIndex="1" styleClass="outline-field"/>

                        <Label text="Thuộc tính 1:" GridPane.rowIndex="4" GridPane.columnIndex="0" styleClass="form-label"/>
                        <TextField fx:id="attributeOneField" GridPane.rowIndex="4" GridPane.columnIndex="1" styleClass="outline-field"/>

                        <Label text="Thuộc tính 2:" GridPane.rowIndex="5" GridPane.columnIndex="0" styleClass="form-label"/>
                        <TextField fx:id="attributeTwoField" GridPane.rowIndex="5" GridPane.columnIndex="1" styleClass="outline-field"/>

                        <Label text="Ngày bắt đầu:" GridPane.rowIndex="6" GridPane.columnIndex="0" styleClass="form-label"/>
                        <DatePicker fx:id="startDatePicker" maxWidth="Infinity" GridPane.rowIndex="6" GridPane.columnIndex="1" styleClass="outline-date"/>

                        <Label text="Giờ bắt đầu:" GridPane.rowIndex="7" GridPane.columnIndex="0" styleClass="form-label"/>
                        <TextField fx:id="startTimeField" promptText="HH:mm[:ss]" GridPane.rowIndex="7" GridPane.columnIndex="1" styleClass="outline-field"/>

                        <Label text="Ngày kết thúc:" GridPane.rowIndex="8" GridPane.columnIndex="0" styleClass="form-label"/>
                        <DatePicker fx:id="endDatePicker" maxWidth="Infinity" GridPane.rowIndex="8" GridPane.columnIndex="1" styleClass="outline-date"/>

                        <Label text="Giờ kết thúc:" GridPane.rowIndex="9" GridPane.columnIndex="0" styleClass="form-label"/>
                        <TextField fx:id="endTimeField" promptText="HH:mm[:ss]" GridPane.rowIndex="9" GridPane.columnIndex="1" styleClass="outline-field"/>
                    </GridPane>

                    <Label text="Mô tả" styleClass="form-label"/>
                    <TextArea fx:id="descriptionArea" prefRowCount="5" wrapText="true" VBox.vgrow="ALWAYS" styleClass="description-box"/>

                    <HBox spacing="10" alignment="CENTER" styleClass="seller-button-row">
                        <Button text="Create" onAction="#handleCreateAuction" maxWidth="Infinity" HBox.hgrow="ALWAYS" styleClass="primary-button create-button"/>
                        <Button text="Update" onAction="#handleUpdateAuction" maxWidth="Infinity" HBox.hgrow="ALWAYS" styleClass="soft-action-button"/>
                        <Button text="Delete" onAction="#handleDeleteAuction" maxWidth="Infinity" HBox.hgrow="ALWAYS" styleClass="danger-button"/>
                        <Button text="Cancel auction" onAction="#handleCancelAuction" maxWidth="Infinity" HBox.hgrow="ALWAYS" styleClass="muted-button"/>
                    </HBox>
                </VBox>
            </items>
        </SplitPane>
    </center>
</BorderPane>

```

## src/main/resources/client/fxml/AdminDashboardView.fxml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.geometry.Insets?>
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.SplitPane?>
<?import javafx.scene.control.TableColumn?>
<?import javafx.scene.control.TableView?>
<?import javafx.scene.layout.BorderPane?>
<?import javafx.scene.layout.HBox?>
<?import javafx.scene.layout.Pane?>
<?import javafx.scene.layout.Priority?>
<?import javafx.scene.layout.VBox?>

<BorderPane xmlns="http://javafx.com/javafx/21" xmlns:fx="http://javafx.com/fxml/1"
            fx:controller="com.auctionhub.client.controller.AdminDashboardController"
            styleClass="dashboard-page admin-page">
    <top>
        <VBox spacing="16" styleClass="page-header admin-header">
            <padding>
                <Insets top="26" right="28" bottom="20" left="28"/>
            </padding>
            <HBox alignment="CENTER_LEFT" spacing="14">
                <VBox spacing="4">
                    <Label text="Admin Dashboard" styleClass="page-title"/>
                    <Label text="Tổng quan người dùng, phiên đấu giá và thao tác vận hành." styleClass="page-subtitle"/>
                </VBox>
                <Pane HBox.hgrow="ALWAYS"/>
                <Button text="REFRESH" onAction="#loadOverview" styleClass="soft-action-button"/>
                <Button text="MARK PAID" onAction="#handleMarkPaid" styleClass="soft-action-button"/>
                <Button text="CANCEL AUCTION" onAction="#handleCancelAuction" styleClass="danger-button"/>
            </HBox>
            <HBox spacing="14" alignment="CENTER_LEFT" styleClass="stats-row">
                <VBox spacing="4" styleClass="stat-card">
                    <Label text="USERS" styleClass="stat-label"/>
                    <Label fx:id="totalUsersLabel" text="0" styleClass="stat-value"/>
                </VBox>
                <VBox spacing="4" styleClass="stat-card">
                    <Label text="AUCTIONS" styleClass="stat-label"/>
                    <Label fx:id="totalAuctionsLabel" text="0" styleClass="stat-value"/>
                </VBox>
                <VBox spacing="4" styleClass="stat-card">
                    <Label text="RUNNING" styleClass="stat-label"/>
                    <Label fx:id="runningAuctionsLabel" text="0" styleClass="stat-value"/>
                </VBox>
                <VBox spacing="4" styleClass="stat-card">
                    <Label text="FINISHED" styleClass="stat-label"/>
                    <Label fx:id="finishedAuctionsLabel" text="0" styleClass="stat-value"/>
                </VBox>
            </HBox>
        </VBox>
    </top>

    <center>
        <SplitPane dividerPositions="0.52" styleClass="clean-split-pane">
            <items>
                <VBox spacing="14" styleClass="admin-table-card">
                    <padding>
                        <Insets top="18" right="18" bottom="18" left="18"/>
                    </padding>
                    <HBox alignment="CENTER_LEFT">
                        <Label text="Người dùng hệ thống" styleClass="card-title"/>
                        <Pane HBox.hgrow="ALWAYS"/>
                        <Label text="USERS" styleClass="live-chip cyan"/>
                    </HBox>
                    <TableView fx:id="userTable" VBox.vgrow="ALWAYS" styleClass="table-view admin-table user-table">
                        <columns>
                            <TableColumn fx:id="usernameColumn" text="Username" prefWidth="165"/>
                            <TableColumn fx:id="userRoleColumn" text="Role" prefWidth="120"/>
                            <TableColumn fx:id="userEmailColumn" text="Email" prefWidth="260"/>
                        </columns>
                    </TableView>
                </VBox>

                <VBox spacing="14" styleClass="admin-table-card">
                    <padding>
                        <Insets top="18" right="18" bottom="18" left="18"/>
                    </padding>
                    <HBox alignment="CENTER_LEFT">
                        <Label text="Danh sách phiên đấu giá" styleClass="card-title"/>
                        <Pane HBox.hgrow="ALWAYS"/>
                        <Label text="AUCTIONS" styleClass="live-chip"/>
                    </HBox>
                    <TableView fx:id="adminAuctionTable" VBox.vgrow="ALWAYS" styleClass="table-view admin-table auction-admin-table">
                        <columns>
                            <TableColumn fx:id="adminAuctionTitleColumn" text="Auction" prefWidth="230"/>
                            <TableColumn fx:id="adminAuctionStatusColumn" text="Status" prefWidth="125"/>
                            <TableColumn fx:id="adminAuctionPriceColumn" text="Current price" prefWidth="155"/>
                        </columns>
                    </TableView>
                </VBox>
            </items>
        </SplitPane>
    </center>
</BorderPane>

```

## src/main/resources/client/fxml/ChatbotPanel.fxml

```xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.geometry.Insets?>
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.ListView?>
<?import javafx.scene.control.TextArea?>
<?import javafx.scene.control.TextField?>
<?import javafx.scene.layout.HBox?>
<?import javafx.scene.layout.Priority?>
<?import javafx.scene.layout.VBox?>

<VBox xmlns="http://javafx.com/javafx/21" xmlns:fx="http://javafx.com/fxml/1"
      fx:controller="com.auctionhub.client.controller.ChatbotController"
      spacing="12" styleClass="chatbot-panel">
    <children>
        <HBox alignment="CENTER_LEFT" spacing="10" styleClass="chatbot-header">
            <padding>
                <Insets top="12" right="14" bottom="12" left="14"/>
            </padding>
            <Label text="☻" styleClass="chatbot-icon"/>
            <Label text="TRỢ LÍ ẢO AUNCTION BOT" styleClass="chatbot-title"/>
            <Label text="✕" styleClass="chatbot-close"/>
        </HBox>

        <VBox spacing="10" VBox.vgrow="ALWAYS" styleClass="chatbot-body">
            <padding>
                <Insets top="14" right="14" bottom="14" left="14"/>
            </padding>
            <TextArea fx:id="conversationArea" editable="false" wrapText="true" VBox.vgrow="ALWAYS" styleClass="chat-area"/>
            <Label text="CÂU HỎI GỢI Ý" alignment="CENTER" maxWidth="Infinity" styleClass="suggestion-pill"/>
            <ListView fx:id="suggestionListView" prefHeight="128" styleClass="suggestion-list"/>
            <HBox spacing="8" alignment="CENTER_LEFT">
                <TextField fx:id="questionField" promptText="Nhập câu hỏi" onAction="#send" HBox.hgrow="ALWAYS" styleClass="chat-input"/>
                <Button text="Gửi" onAction="#send" styleClass="chat-send-button"/>
            </HBox>
            <Button text="Xóa hội thoại" onAction="#clearConversation" maxWidth="Infinity" styleClass="muted-button"/>
        </VBox>
    </children>
</VBox>

```

## src/main/resources/client/css/app.css

```css
.root {
    -fx-font-family: "Segoe UI", "Arial", sans-serif;
    -fx-font-size: 14px;
    -fx-text-fill: #1f1f1f;
}

* {
    -fx-focus-color: transparent;
    -fx-faint-focus-color: transparent;
}

.app-root {
    -fx-background-color: #ffffff;
}

.auth-root {
    -fx-background-color: #ffffff;
}

.auth-shell {
    -fx-background-color: #ffffff;
}

.auth-hero {
    -fx-background-color: linear-gradient(to bottom right, #8f1717 0%, #bd3030 42%, #d54343 100%);
    -fx-background-radius: 0;
    -fx-effect: innershadow(gaussian, rgba(0, 0, 0, 0.25), 26, 0.20, 0, 0);
}

.hero-glow {
    -fx-background-color: rgba(255, 255, 255, 0.78);
    -fx-background-radius: 999;
    -fx-effect: dropshadow(gaussian, rgba(255, 255, 255, 0.95), 26, 0.45, 0, 0);
    -fx-opacity: 0.72;
}

.hero-glow-one {
    -fx-pref-width: 780px;
    -fx-pref-height: 32px;
    -fx-rotate: -7;
}

.hero-glow-two {
    -fx-pref-width: 720px;
    -fx-pref-height: 26px;
    -fx-rotate: -21;
}

.hero-brand {
    -fx-font-size: 58px;
    -fx-font-weight: bold;
    -fx-text-fill: #ffffff;
}

.hero-subtitle {
    -fx-text-fill: rgba(255, 255, 255, 0.86);
    -fx-font-size: 17px;
    -fx-font-weight: bold;
}

.auth-content {
    -fx-background-color: #ffffff;
}

.auth-nav-link {
    -fx-font-size: 21px;
    -fx-text-fill: #1f1f1f;
    -fx-font-weight: normal;
}

.auth-nav-link.active {
    -fx-font-weight: bold;
}

.auth-login-pill {
    -fx-background-color: #d61d2d;
    -fx-text-fill: white;
    -fx-font-size: 20px;
    -fx-font-weight: bold;
    -fx-padding: 15 42 15 42;
    -fx-background-radius: 999;
}

.auth-login-link,
.auth-login-link:visited {
    -fx-background-color: #d61d2d;
    -fx-text-fill: white;
    -fx-font-size: 18px;
    -fx-font-weight: bold;
    -fx-padding: 12 34 12 34;
    -fx-background-radius: 999;
    -fx-border-color: transparent;
    -fx-underline: false;
}

.auth-form-card {
    -fx-background-color: transparent;
}

.register-card {
    -fx-padding: 0 0 8 0;
}

.auth-title {
    -fx-font-size: 42px;
    -fx-font-weight: bold;
    -fx-text-fill: #a61d1d;
}

.auth-lead {
    -fx-text-fill: #737373;
    -fx-font-size: 14px;
    -fx-alignment: center;
}

.input-shell {
    -fx-background-color: #e7e7e7;
    -fx-background-radius: 0;
    -fx-border-color: transparent transparent #a9d6d4 transparent;
    -fx-border-width: 0 0 1 0;
    -fx-padding: 0 18 0 18;
    -fx-min-height: 58px;
    -fx-pref-height: 58px;
}

.input-shell.compact {
    -fx-min-height: 48px;
    -fx-pref-height: 48px;
}

.input-icon {
    -fx-font-size: 19px;
    -fx-text-fill: #8f1717;
    -fx-min-width: 24px;
    -fx-alignment: center;
}

.input-inside,
.input-inside:focused {
    -fx-background-color: transparent;
    -fx-border-color: transparent;
    -fx-background-insets: 0;
    -fx-border-width: 0;
    -fx-padding: 0;
    -fx-font-size: 19px;
    -fx-prompt-text-fill: #8f8f8f;
    -fx-text-fill: #222222;
}

.auth-extra-row {
    -fx-padding: 0 6 18 6;
}

.remember-check {
    -fx-text-fill: #8a8a8a;
    -fx-font-size: 15px;
    -fx-font-style: italic;
}

.remember-check .box {
    -fx-background-color: white;
    -fx-border-color: #8a8a8a;
    -fx-border-radius: 2;
    -fx-background-radius: 2;
}

.flat-link,
.flat-link:visited {
    -fx-text-fill: #8a8a8a;
    -fx-font-size: 15px;
    -fx-font-style: italic;
    -fx-underline: false;
    -fx-border-color: transparent;
}

.login-submit-button {
    -fx-background-color: #be3a38;
    -fx-text-fill: #ffffff;
    -fx-font-size: 18px;
    -fx-font-weight: bold;
    -fx-background-radius: 0;
    -fx-border-color: transparent;
    -fx-cursor: hand;
}

.login-submit-button:hover {
    -fx-background-color: #a91e1e;
}

.auth-muted {
    -fx-text-fill: #1f2937;
    -fx-font-size: 17px;
}

.register-link,
.register-link:visited {
    -fx-text-fill: #e01d2e;
    -fx-font-size: 17px;
    -fx-underline: false;
    -fx-border-color: transparent;
}

.form-note {
    -fx-background-color: #fff7f7;
    -fx-border-color: #e5b0b0;
    -fx-border-width: 1;
    -fx-border-radius: 12;
    -fx-background-radius: 12;
    -fx-padding: 8 12 8 12;
    -fx-text-fill: #8f1717;
}

.auth-status-row {
    -fx-padding: 4 0 0 0;
}

.demo-hint {
    -fx-alignment: center;
}

.auth-combo {
    -fx-background-color: #e7e7e7;
    -fx-background-radius: 0;
    -fx-border-color: transparent transparent #a9d6d4 transparent;
    -fx-border-width: 0 0 1 0;
    -fx-min-height: 48px;
    -fx-pref-height: 48px;
    -fx-font-size: 16px;
}

.auth-combo .list-cell {
    -fx-text-fill: #333333;
}

.shell-root {
    -fx-background-color: #f6f0f0;
}

.shell-header {
    -fx-background-color: #bd3835;
    -fx-effect: dropshadow(gaussian, rgba(80, 22, 22, 0.14), 14, 0.18, 0, 4);
}

.brand-gavel {
    -fx-font-size: 27px;
    -fx-text-fill: white;
    -fx-rotate: -20;
}

.shell-brand {
    -fx-font-size: 24px;
    -fx-font-weight: bold;
    -fx-text-fill: white;
}

.user-chip {
    -fx-background-color: rgba(255, 255, 255, 0.18);
    -fx-text-fill: white;
    -fx-padding: 8 14 8 14;
    -fx-background-radius: 999;
    -fx-font-weight: bold;
}

.role-chip {
    -fx-background-color: #ffffff;
    -fx-text-fill: #b21f1f;
    -fx-padding: 8 14 8 14;
    -fx-background-radius: 999;
    -fx-font-weight: bold;
}

.header-logout-button {
    -fx-background-color: transparent;
    -fx-text-fill: white;
    -fx-font-size: 16px;
    -fx-font-weight: bold;
    -fx-border-color: rgba(255, 255, 255, 0.55);
    -fx-border-radius: 999;
    -fx-background-radius: 999;
    -fx-padding: 8 20 8 20;
    -fx-cursor: hand;
}

.header-logout-button:hover {
    -fx-background-color: rgba(255, 255, 255, 0.16);
}

.shell-body {
    -fx-background-color: #f7f3f3;
}

.sidebar {
    -fx-background-color: linear-gradient(to bottom, #bf3734, #a61d1d);
    -fx-background-radius: 22;
    -fx-effect: dropshadow(gaussian, rgba(99, 20, 20, 0.16), 16, 0.22, 0, 6);
}

.sidebar-caption {
    -fx-text-fill: rgba(255, 255, 255, 0.75);
    -fx-font-size: 12px;
    -fx-font-weight: bold;
}

.sidebar-button {
    -fx-background-color: transparent;
    -fx-text-fill: #ffffff;
    -fx-font-weight: bold;
    -fx-font-size: 15px;
    -fx-alignment: CENTER_LEFT;
    -fx-padding: 12 14 12 14;
    -fx-background-radius: 14;
    -fx-cursor: hand;
}

.sidebar-button:hover,
.sidebar-button.active {
    -fx-background-color: #ffffff;
    -fx-text-fill: #b21f1f;
}

.sidebar-help-card {
    -fx-background-color: rgba(255, 255, 255, 0.14);
    -fx-background-radius: 16;
    -fx-padding: 14;
}

.sidebar-help-title {
    -fx-text-fill: #ffffff;
    -fx-font-weight: bold;
}

.sidebar-help-text {
    -fx-text-fill: rgba(255, 255, 255, 0.78);
    -fx-font-size: 12px;
}

.content-host {
    -fx-background-color: transparent;
}

.chat-host {
    -fx-background-color: transparent;
}

.dashboard-page {
    -fx-background-color: #ffffff;
    -fx-background-radius: 22;
}

.page-header {
    -fx-background-color: #ffffff;
    -fx-background-radius: 22 22 0 0;
}

.page-title {
    -fx-font-size: 34px;
    -fx-font-weight: bold;
    -fx-text-fill: #d31d2d;
}

.page-subtitle {
    -fx-text-fill: #6b6b6b;
    -fx-font-size: 14px;
}

.filter-bar {
    -fx-padding: 0 0 4 0;
}

.search-field {
    -fx-background-color: #ffffff;
    -fx-border-color: #b21f1f;
    -fx-border-width: 2;
    -fx-border-radius: 999;
    -fx-background-radius: 999;
    -fx-padding: 8 18 8 18;
    -fx-font-size: 15px;
    -fx-prompt-text-fill: #e28a8a;
}

.search-field:focused {
    -fx-border-color: #d61d2d;
    -fx-effect: dropshadow(gaussian, rgba(211, 29, 45, 0.16), 10, 0.25, 0, 0);
}

.filter-combo {
    -fx-background-color: #d31d2d;
    -fx-background-radius: 999;
    -fx-border-radius: 999;
    -fx-border-color: transparent;
    -fx-min-height: 38px;
    -fx-font-weight: bold;
}

.filter-combo .list-cell {
    -fx-text-fill: white;
    -fx-font-weight: bold;
    -fx-alignment: center;
}

.filter-combo .arrow {
    -fx-background-color: white;
}

.combo-box-popup .list-view {
    -fx-background-color: #eeeeee;
    -fx-background-radius: 0 0 12 12;
    -fx-border-color: transparent;
    -fx-padding: 0;
}

.combo-box-popup .list-view .list-cell {
    -fx-background-color: #eeeeee;
    -fx-text-fill: #111111;
    -fx-font-size: 15px;
    -fx-alignment: center;
    -fx-padding: 10 16 10 16;
}

.combo-box-popup .list-view .list-cell:hover,
.combo-box-popup .list-view .list-cell:selected {
    -fx-background-color: #e26670;
    -fx-text-fill: white;
}

.pill-button,
.soft-action-button,
.secondary-red-button,
.primary-button,
.danger-button,
.muted-button,
.chat-send-button {
    -fx-background-radius: 999;
    -fx-border-radius: 999;
    -fx-font-weight: bold;
    -fx-cursor: hand;
    -fx-padding: 9 18 9 18;
}

.pill-button,
.primary-button {
    -fx-background-color: #d31d2d;
    -fx-text-fill: white;
}

.pill-button:hover,
.primary-button:hover {
    -fx-background-color: #ac1a1a;
}

.secondary-red-button {
    -fx-background-color: #c13a38;
    -fx-text-fill: white;
}

.soft-action-button {
    -fx-background-color: #eeeeee;
    -fx-text-fill: #c2232b;
}

.soft-action-button:hover {
    -fx-background-color: #f7d8d8;
}

.danger-button {
    -fx-background-color: #d31d2d;
    -fx-text-fill: white;
}

.danger-button:hover {
    -fx-background-color: #9f1717;
}

.muted-button {
    -fx-background-color: #eeeeee;
    -fx-text-fill: #a61d1d;
}

.clean-split-pane {
    -fx-background-color: #ffffff;
    -fx-padding: 0 20 20 20;
}

.clean-split-pane > .split-pane-divider {
    -fx-background-color: transparent;
    -fx-padding: 0 6 0 6;
}

.auction-list-card,
.seller-list-card,
.seller-form-card,
.admin-table-card,
.detail-card {
    -fx-background-color: #eeeeee;
    -fx-background-radius: 22;
    -fx-border-radius: 22;
    -fx-border-color: transparent;
    -fx-effect: dropshadow(gaussian, rgba(80, 22, 22, 0.08), 12, 0.18, 0, 4);
}

.detail-scroll {
    -fx-background-color: transparent;
    -fx-background: transparent;
}

.detail-scroll > .viewport {
    -fx-background-color: transparent;
}

.detail-pane {
    -fx-background-color: #ffffff;
}

.card-title {
    -fx-font-size: 18px;
    -fx-font-weight: bold;
    -fx-text-fill: #1f1f1f;
}

.live-chip {
    -fx-background-color: #d31d2d;
    -fx-text-fill: white;
    -fx-padding: 8 14 8 14;
    -fx-background-radius: 999;
    -fx-font-weight: bold;
    -fx-font-size: 12px;
}

.live-chip.cyan {
    -fx-background-color: #14bfd4;
}

.detail-heading {
    -fx-font-size: 30px;
    -fx-font-weight: bold;
    -fx-text-fill: #d31d2d;
}

.detail-title {
    -fx-font-size: 22px;
    -fx-font-weight: bold;
    -fx-text-fill: #111111;
}

.detail-meta {
    -fx-text-fill: #666666;
    -fx-font-size: 14px;
}

.info-grid {
    -fx-padding: 8 0 8 0;
}

.info-label,
.form-label {
    -fx-text-fill: #1f1f1f;
    -fx-font-size: 15px;
    -fx-font-weight: bold;
}

.info-value {
    -fx-text-fill: #333333;
    -fx-font-size: 15px;
}

.status-badge {
    -fx-background-color: #d31d2d;
    -fx-text-fill: white;
    -fx-padding: 7 14 7 14;
    -fx-background-radius: 999;
    -fx-font-weight: bold;
}

.outline-field,
.outline-date {
    -fx-background-color: #ffffff;
    -fx-border-color: #d31d2d;
    -fx-border-width: 1.4;
    -fx-border-radius: 999;
    -fx-background-radius: 999;
    -fx-padding: 7 13 7 13;
    -fx-prompt-text-fill: #d78585;
}

.outline-field:focused,
.outline-date:focused {
    -fx-border-color: #a61d1d;
    -fx-effect: dropshadow(gaussian, rgba(211, 29, 45, 0.12), 8, 0.22, 0, 0);
}

.description-box {
    -fx-background-color: #ffffff;
    -fx-border-color: #ead4d4;
    -fx-border-width: 1;
    -fx-border-radius: 14;
    -fx-background-radius: 14;
    -fx-control-inner-background: #ffffff;
    -fx-padding: 6;
}

.description-box .content {
    -fx-background-color: #ffffff;
    -fx-background-radius: 14;
}

.bid-button {
    -fx-min-width: 120px;
}

.section-pill-title {
    -fx-background-color: #eeeeee;
    -fx-text-fill: #d31d2d;
    -fx-font-size: 17px;
    -fx-font-weight: bold;
    -fx-padding: 7 16 7 16;
    -fx-background-radius: 999;
}

.table-view {
    -fx-background-color: transparent;
    -fx-border-color: transparent;
    -fx-table-cell-border-color: transparent;
    -fx-padding: 0;
}

.table-view .column-header-background {
    -fx-background-color: #bd3835;
    -fx-background-radius: 14 14 0 0;
    -fx-padding: 4 0 4 0;
}

.table-view .column-header,
.table-view .filler {
    -fx-background-color: transparent;
    -fx-border-color: transparent;
}

.table-view .column-header .label {
    -fx-text-fill: #ffffff;
    -fx-font-weight: bold;
    -fx-font-size: 13px;
    -fx-alignment: CENTER_LEFT;
}

.table-view .table-row-cell {
    -fx-background-color: #eeeeee;
    -fx-border-color: transparent transparent #bcbcbc transparent;
    -fx-border-width: 0 0 1 0;
    -fx-cell-size: 56px;
}

.table-view .table-row-cell:odd {
    -fx-background-color: #f5f5f5;
}

.table-view .table-row-cell:selected {
    -fx-background-color: #d31d2d;
    -fx-table-cell-border-color: transparent;
}

.table-view .table-row-cell:selected .table-cell {
    -fx-text-fill: #ffffff;
}

.table-view .table-cell {
    -fx-border-color: transparent;
    -fx-text-fill: #1f1f1f;
    -fx-font-weight: bold;
    -fx-padding: 10 10 10 10;
}

.table-view .placeholder .label {
    -fx-text-fill: #8f8f8f;
    -fx-font-weight: bold;
}

.price-chart {
    -fx-background-color: #ffffff;
    -fx-background-radius: 14;
    -fx-padding: 8;
}

.price-chart .chart-plot-background {
    -fx-background-color: #fff8f8;
}

.price-chart .chart-series-line {
    -fx-stroke: #d31d2d;
    -fx-stroke-width: 3px;
}

.price-chart .chart-line-symbol {
    -fx-background-color: #d31d2d, white;
}

.seller-header,
.admin-header {
    -fx-background-color: #ffffff;
}

.seller-form-grid {
    -fx-padding: 6 0 4 0;
}

.form-combo {
    -fx-background-color: #eeeeee;
    -fx-background-radius: 999;
    -fx-border-radius: 999;
    -fx-border-color: transparent;
    -fx-min-height: 36px;
}

.form-combo .list-cell {
    -fx-text-fill: #c2232b;
    -fx-font-weight: bold;
    -fx-alignment: center;
}

.create-button {
    -fx-background-color: #14bfd4;
}

.create-button:hover {
    -fx-background-color: #0aa1b5;
}

.seller-button-row {
    -fx-padding: 4 0 0 0;
}

.stats-row {
    -fx-padding: 2 0 0 0;
}

.stat-card {
    -fx-background-color: #eeeeee;
    -fx-background-radius: 999;
    -fx-padding: 10 18 10 18;
    -fx-min-width: 130px;
    -fx-alignment: center;
}

.stat-label {
    -fx-text-fill: #111111;
    -fx-font-size: 12px;
    -fx-font-weight: bold;
}

.stat-value {
    -fx-background-color: #ffffff;
    -fx-text-fill: #1f1f1f;
    -fx-font-weight: bold;
    -fx-font-size: 16px;
    -fx-background-radius: 999;
    -fx-padding: 4 10 4 10;
}

.chatbot-panel {
    -fx-background-color: #eeeeee;
    -fx-background-radius: 22;
    -fx-border-radius: 22;
    -fx-border-color: transparent;
    -fx-effect: dropshadow(gaussian, rgba(80, 22, 22, 0.10), 14, 0.18, 0, 4);
}

.chatbot-header {
    -fx-background-color: #a71919;
    -fx-background-radius: 22 22 0 0;
}

.chatbot-icon,
.chatbot-close {
    -fx-text-fill: #ffffff;
    -fx-font-size: 20px;
    -fx-font-weight: bold;
}

.chatbot-title {
    -fx-text-fill: white;
    -fx-font-size: 14px;
    -fx-font-weight: bold;
}

.chatbot-body {
    -fx-background-color: #eeeeee;
    -fx-background-radius: 0 0 22 22;
}

.chat-area {
    -fx-control-inner-background: #eeeeee;
    -fx-background-color: #eeeeee;
    -fx-border-color: transparent;
    -fx-font-size: 13px;
}

.chat-area .content {
    -fx-background-color: #eeeeee;
}

.suggestion-pill {
    -fx-background-color: #969696;
    -fx-background-radius: 999;
    -fx-text-fill: white;
    -fx-font-weight: bold;
    -fx-padding: 7 12 7 12;
}

.suggestion-list {
    -fx-background-color: transparent;
    -fx-border-color: transparent;
}

.suggestion-list .list-cell {
    -fx-background-color: #ffffff;
    -fx-background-radius: 10;
    -fx-padding: 8 10 8 10;
    -fx-text-fill: #333333;
}

.suggestion-list .list-cell:empty {
    -fx-background-color: transparent;
}

.chat-input {
    -fx-background-color: #ffffff;
    -fx-border-color: #a71919;
    -fx-border-width: 2;
    -fx-border-radius: 999;
    -fx-background-radius: 999;
    -fx-padding: 8 14 8 14;
}

.chat-send-button {
    -fx-background-color: #a71919;
    -fx-text-fill: white;
}

.hint {
    -fx-text-fill: #7b7b7b;
    -fx-font-size: 12px;
}

.button:disabled {
    -fx-opacity: 0.55;
}

```

